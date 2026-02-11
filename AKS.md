# Production AKS Architecture Guide
*Real-World Implementation of Kubernetes Concepts*

## Table of Contents
- [Cluster Architecture Overview](#cluster-architecture-overview)
- [What We Studied vs What You're Seeing](#what-we-studied-vs-what-youre-seeing)
- [Deep Dive Sections](#deep-dive-sections)

---

## Cluster Architecture Overview

### Two-Tier Cluster Strategy

#### **Regular Clusters** - Application Workloads
Regular clusters host the main Pulse microservices and handle the primary application load:

```
Environment Distribution:
┌─────────────────┬──────────────────┬────────────────────┐
│ Environment     │ Clusters         │ Purpose            │
├─────────────────┼──────────────────┼────────────────────┤
│ DEV             │ 1 cluster        │ Development        │
│ QA              │ 1 cluster        │ Quality Assurance  │
│ INT             │ 2 clusters       │ Integration Testing│
│ PROD            │ 2 clusters       │ Production         │
└─────────────────┴──────────────────┴────────────────────┘

Geographic Distribution (INT & PROD):
┌─────────────────┬──────────────────┬────────────────────┐
│ Cluster Role    │ Region           │ Purpose            │
├─────────────────┼──────────────────┼────────────────────┤
│ Primary         │ Central US       │ Active traffic     │
│ Failover        │ East US2         │ Disaster recovery  │
└─────────────────┴──────────────────┴────────────────────┘
```

**Why This Design?**
- **DEV/QA**: Single clusters sufficient for lower-stakes environments
- **INT/PROD**: Dual clusters provide high availability and disaster recovery
- **Cross-region**: Protects against regional Azure outages

#### **Shared Clusters** - Common Services
Shared clusters host services used across multiple environments:

```
Shared Cluster Distribution:
┌─────────────────┬──────────────────┬────────────────────┐
│ Environment     │ Services Hosted  │ Used By            │
├─────────────────┼──────────────────┼────────────────────┤
│ INT Shared      │ Auth, Logging,   │ DEV, QA, INT envs  │
│                 │ Service Mesh     │                    │
├─────────────────┼──────────────────┼────────────────────┤
│ PROD Shared     │ Auth, Logging,   │ PROD environment   │
│                 │ Service Mesh     │                    │
└─────────────────┴──────────────────┴────────────────────┘
```

**Benefits:**
- **Resource Efficiency**: Avoid duplicating common services
- **Centralized Management**: Single point for cross-cutting concerns
- **Cost Optimization**: Shared infrastructure reduces overhead

### Node Pool Architecture

Each cluster contains two distinct node pools:

#### **System Pool** - Azure Managed

**⚠️ Important Clarification:**
The System Pool does **NOT** contain the Kubernetes Control Plane components (API Server, Scheduler, Controller Manager). Those are fully managed by Azure and run separately.

**What System Pool Actually Contains:**
```
System Pool Components (Data Plane):
┌─────────────────┬──────────────────────────────────────┐
│ Management      │ Azure Portal                         │
│ Purpose         │ Kubernetes node-level components    │
│ Components      │ • kube-proxy (networking)           │
│                 │ • CoreDNS (DNS resolution)          │
│                 │ • Azure CNI (container networking)  │
│                 │ • Cluster autoscaler (node scaling) │
│                 │ • Azure Monitor agents              │
│                 │ • Security agents                   │
│ Scaling         │ Manual through Azure Portal         │
│ Resource Usage  │ Low (system overhead only)          │
└─────────────────┴──────────────────────────────────────┘

Control Plane Components (Azure Managed - NOT in System Pool):
┌─────────────────┬──────────────────────────────────────┐
│ Location        │ Azure's managed infrastructure       │
│ Components      │ • API Server                        │
│                 │ • Scheduler                         │
│                 │ • Controller Manager                │
│                 │ • etcd                              │
│ Access          │ Via private endpoints (VPN required)│
│ Management      │ Fully managed by Azure              │
└─────────────────┴──────────────────────────────────────┘

🔐 **Private Endpoint Access Pattern:**
Each cluster has ONE management endpoint (API Server gateway):

┌─────────────────────────────────────────────────────────────────┐
│                     Management Endpoints                        │
├─────────────────────────────────────────────────────────────────┤
│ DEV     │ 10.62.0.4      │ k8s-aks-dev-us-c01-pr-f44fv32n...   │
│ QA      │ 10.62.128.4    │ k8s-aks-qa-us-c01-pr-fhyr8ude...    │
│ INT-PR  │ 10.63.0.4      │ k8s-aks-int-us-c01-pr-g08iorb4...   │
│ INT-FA  │ 10.63.128.4    │ k8s-aks-int-us-c01-fa-9433b2jo...   │
│ PROD-PR │ 10.64.0.4      │ k8s-aks-prod-us-c01-pr-5eg1lrw3...  │
│ PROD-FA │ 10.65.0.4      │ k8s-aks-prod-us-c01-fa-whcu65f9...  │
│ SH-INT  │ 10.66.8.4      │ shared-aks-int-us-c01-pr-b42cevr2...│
│ SH-PROD │ 10.66.16.4     │ shared-aks-prod-us-c01-pr-gibr10k4..│
└─────────────────────────────────────────────────────────────────┘

**Why Called "Management Endpoint"?**
- **Purpose**: Manages/controls the entire cluster
- **Gateway**: Single entry point to ALL Control Plane operations
- **What flows through it**: kubectl commands, API calls, cluster administration

**What Each DNS Entry Actually Points To:**
```
DNS Entry: k8s-aks-dev-us-c01-pr-f44fv32n.84c916f8.privatelink...
    ↓
API Server (The ONLY component you directly access)
    ↓ (Internal Azure communication - invisible to you)
├── Scheduler (schedules pods to nodes)
├── Controller Manager (manages cluster state)
├── etcd (stores all cluster data)
└── Other control plane components
```

**When You Run kubectl Commands:**

```bash
kubectl get pods
# This goes to → API Server (via the private endpoint)
# API Server talks to → etcd (to get pod data)
# API Server returns → pod information to you

kubectl create deployment my-app --image=nginx
# This goes to → API Server (via the private endpoint)
# API Server stores → deployment spec in etcd
# API Server notifies → Controller Manager
# Controller Manager creates → ReplicaSet
# Scheduler assigns → pods to nodes
```

**Step-by-Step Flow Example:**
```
When you run: kubectl get pods

Step 1: Your workstation → (via GlobalProtect VPN)
Step 2: Private DNS resolves → 10.62.0.4 (DEV cluster)
Step 3: Private endpoint → API Server
Step 4: API Server queries → etcd (for pod data)
Step 5: API Server returns → pod list to you
```

**From Our Original Study:**
```yaml
# What we learned:
Control Plane: "API Server, Scheduler, Controller Manager"
Data Plane: "kubelet, kube-proxy, container runtime"

# What you see in production:
Control Plane: "Fully managed by Azure (separate from any node pool)"
System Pool: "Essential node-level components (part of Data Plane)"
User Pool: "Your application workloads"
```

#### **User Pool** - Spot.io Managed
```
User Pool Characteristics:
┌─────────────────┬──────────────────────────────────────┐
│ Management      │ Spot.io Ocean Console               │
│ Purpose         │ Application workloads                │
│ Components      │ • Pulse microservices               │
│                 │ • Application databases             │
│                 │ • Custom applications               │
│                 │ • Business logic containers         │
│ Scaling         │ Automatic via Spot.io algorithms    │
│ Instance Types  │ Spot instances (cost optimized)     │
│ Node Types      │ Various VM sizes based on workload  │
└─────────────────┴──────────────────────────────────────┘
```

**Reference to Our Original Study:**
```
From Our Study Guide - Remember the 26-Step AKS Process?

Step 5: "Azure creates worker nodes in your subscription"
Step 6: "kubelet starts on each node and registers with API Server"

In Production:
├── System Pool Nodes
│   ├── kubelet (registers with Azure-managed API Server)
│   ├── kube-proxy (handles Service networking)
│   └── CoreDNS (provides DNS for the cluster)
│
└── User Pool Nodes  
    ├── kubelet (registers with same API Server)
    ├── kube-proxy (handles Service networking)
    ├── Your Pulse microservices (Pods)
    └── Application databases (Pods)
```

**Why Two Pools?**
- **System Pool**: Critical infrastructure that must always be available
- **User Pool**: Cost-optimized nodes that can be terminated/replaced for savings
- **Isolation**: System components protected from application resource pressure

### Infrastructure as Code Implementation

All this cluster infrastructure is deployed using **Terraform** from the `platform-infrastructure` repository:

```
Repository: C:\AI-Services\platform-infrastructure
├── azure/
│   └── k8s-cluster-infra/     # AKS cluster definitions
│       ├── main.tf            # Cluster and node pool resources
│       ├── variables.tf       # Environment-specific variables
│       └── backend/           # Terraform state configuration
└── .harness/                  # CI/CD pipeline definitions
    └── Azure-K8S/            # Deployment automation
```

**Terraform Components:**
```hcl
# Example structure (simplified)
resource "azurerm_kubernetes_cluster" "main" {
  name     = var.cluster_name
  location = var.location
  
  default_node_pool {
    name                = "system"
    node_count         = var.system_node_count
    vm_size           = "Standard_D2s_v3"
    type              = "SystemPool"
  }
}

resource "azurerm_kubernetes_cluster_node_pool" "user" {
  name                  = "user"
  kubernetes_cluster_id = azurerm_kubernetes_cluster.main.id
  vm_size              = "Standard_D4s_v3"
  node_count           = var.user_node_count
  
  # Spot.io integration through labels and taints
  node_labels = {
    "spotinst.io/node-lifecycle" = "spot"
  }
}
```

**Pipeline Integration:**
- **Terraform**: Defines infrastructure declaratively
- **Azure-K8S Pipeline**: Automates deployment across environments
- **Environment Promotion**: DEV → QA → INT → PROD
- **State Management**: Shared Terraform state in Azure Storage

This connects directly to what we learned about **Infrastructure as Code** patterns in our original study!

### 🔑 **Security & Access Control Deep Dive**

#### **Why Private Clusters & VPN Access?**

**Security Architecture from Our Study:**
- **Control Plane**: Must be protected from public internet
- **API Server**: Gateway to entire cluster - needs enterprise security
- **Authentication**: Azure AD integration for corporate identity

**Production Implementation:**
```
Security Layers:
┌─────────────────────────────────────────────────────────────┐
│ 1. Corporate Network (GlobalProtect VPN)                   │
│    ├── Employee authentication                             │
│    ├── Network access control                             │
│    └── Audit logging                                      │
│                           ↓                                │
│ 2. Azure Private Network                                   │
│    ├── Private endpoints (no public internet access)       │
│    ├── Network security groups                            │
│    └── Azure firewall rules                               │
│                           ↓                                │
│ 3. Kubernetes RBAC                                        │
│    ├── Azure AD integration                               │
│    ├── Role-based permissions                             │
│    └── Namespace isolation                                │
└─────────────────────────────────────────────────────────────┘
```

#### **Access Process Step-by-Step:**

**1. DNS Resolution Setup:**
```bash
# Add to C:\Windows\System32\drivers\etc\hosts
10.62.0.4 k8s-aks-dev-us-c01-pr-f44fv32n.84c916f8.privatelink.centralus.azmk8s.io
# This maps the cluster's private IP to its management endpoint
```

**2. Authentication Flow:**
```bash
# Step 1: Azure login
az login
# Authenticates you with Azure AD

# Step 2: Select subscription  
az account set --subscription f5bf114d-c655-458b-b1dd-2ed2aab5ce46

# Step 3: Get cluster credentials
az aks get-credentials --resource-group k8s-rg-dev-us-c01-pr --name k8s-aks-dev-us-c01-pr

# Step 4: Convert to Azure AD authentication
kubelogin convert-kubeconfig -l azurecli

# Step 5: Test access
kubectl get deployments --all-namespaces=true
```

**3. What Happens Behind the Scenes:**
```yaml
Your kubectl command:
  ↓ (via GlobalProtect VPN to corporate network)
Private DNS resolution: 
  ↓ (10.62.0.4 = k8s-aks-dev-us-c01-pr-f44fv32n...)
API Server endpoint:
  ↓ (Azure AD token validation)
Kubernetes RBAC check:
  ↓ (your permissions verified)
API Server processes request:
  ↓ (talks to etcd, scheduler, etc.)
Response back to you:
  ↓ (cluster information/status)
```

#### **Why This Security Model?**

**Enterprise Requirements:**
- **Zero Trust**: No public internet access to cluster management
- **Identity Integration**: Uses corporate Azure AD for authentication  
- **Audit Trail**: All cluster access is logged and traceable
- **Network Segregation**: Management traffic isolated from application traffic

**From Our Original Study Connection:**
- **API Server**: Still the single entry point (as we learned)
- **Private vs Public**: Production enhancement for security
- **RBAC**: Enterprise-grade permissions vs basic authentication

This security model ensures that cluster management is as secure as accessing any other corporate system!

---

## What We Studied vs What You're Seeing

### 📚 **Kubernetes Architecture Concepts**

**From Our Study Guide:**
- Control Plane vs Data Plane separation
- Azure-managed Control Plane in AKS
- Node pools for different workload types

**In Production:**
```yaml
# What we learned conceptually:
Control Plane: "Azure manages this"
Data Plane: "Your application nodes"

# What you see implemented:
System Pool: "Azure-managed Kubernetes components"
User Pool: "Your Pulse microservices"
Private Clusters: "Management endpoints require VPN access"
```

### 🌐 **Service Types & Networking**

**From Our Study Guide:**
- LoadBalancer: External access
- ClusterIP: Internal communication
- NodePort: Direct node access

**In Production:**
```yaml
# What we learned:
LoadBalancer: "Exposes service externally"
ClusterIP: "Internal service communication"

# What you see implemented:
Kong Enterprise Gateway External: "LoadBalancer + Authentication"
Kong OSS Gateway Internal: "Enhanced ClusterIP with routing"
Service Mesh: "Advanced internal communication control"
```

### 🏗️ **High Availability Patterns**

**From Our Study Guide:**
- Multi-region deployments
- Replica sets for redundancy
- Health checks and auto-healing

**In Production:**
```yaml
# What we learned:
"Deploy across regions for HA"

# What you see implemented:
Primary Cluster: "Central US - Active traffic"
Failover Cluster: "East US2 - Standby for disasters"
Service Mesh: "Manages failover logic between regions"
```

### 🔧 **Node Management**

**From Our Study Guide:**
- Node pools for different workloads
- Scaling based on demand
- Resource isolation

**In Production:**
```yaml
# What we learned:
"Different node types for different needs"

# What you see implemented:
System Pool: "Kubernetes components only"
User Pool: "Cost-optimized spot instances"
Spot.io Integration: "Intelligent scaling and cost management"
```

---

## Deep Dive Sections
*[To be expanded in subsequent sections]*

### 🚀 Coming Up:
1. **Infrastructure as Code Deep Dive**
   - Terraform implementation details
   - Pipeline automation with Azure-K8S

2. **Security & Access Control**
   - Azure RBAC integration
   - VPN and private endpoint setup
   - Service mesh security policies

3. **Monitoring & Observability**
   - Dynatrace integration patterns
   - Splunk logging architecture
   - Kubernetes events and metrics

4. **Cost Optimization Strategies**
   - Spot.io Ocean controller deep dive
   - Resource allocation patterns
   - Scaling algorithms and policies

5. **Service Mesh Implementation**
   - Inter-service communication
   - Traffic routing and load balancing
   - Security policies and encryption

6. **Disaster Recovery & Business Continuity**
   - Failover automation
   - Data replication strategies
   - Recovery time objectives (RTO)

---

*This guide connects theoretical Kubernetes knowledge with real-world enterprise implementation patterns used in the Pulse platform.*