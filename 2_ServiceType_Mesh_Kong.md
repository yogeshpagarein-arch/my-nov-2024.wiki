# SECTION 1: Foundation Concepts

## What We Studied vs Production Reality

### 📚 **Connecting Theory to Practice**

**From Our Study Guide vs Production Implementation:**

| **Study Concept** | **Production Reality** | **Example** |
|-------------------|------------------------|-------------|
| **Control Plane vs Data Plane** | Azure-managed Control Plane in AKS | Private endpoints for cluster management |
| **Service Types (ClusterIP, LoadBalancer)** | ClusterIP + Kong Gateway pattern | `dev-clientpatient-api-svc` (ClusterIP) + `dev-clientpatient-api-primary` (Kong route) |
| **Raw YAML deployment** | Harness templates with values.yaml | Environment-specific configuration management |
| **Manual kubectl commands** | Automated CI/CD pipelines | Harness.io deployment automation |
| **Single cluster concepts** | Multi-cluster, multi-region strategy | DEV(1) → QA(1) → INT(2) → PROD(2) clusters |

### 🎯 **Key Production Patterns You'll See**

**1. Dual Service Architecture:**
```
What We Studied:
└── One ClusterIP service for internal communication

Production Pattern:
├── dev-clientpatient-api-svc (ClusterIP: 10.234.241.80) ← Standard Kubernetes service
└── dev-clientpatient-api-primary (ClusterIP: 10.234.241.251) ← Kong Gateway route configuration
```

**2. Environment Management:**
```
What We Studied:
└── Single environment with hardcoded values

Production Pattern:
├── values.yaml (base configuration)
├── dev environment overrides
├── qa environment overrides
└── prod environment overrides
```

**3. Security Layers:**
```
What We Studied:
└── Basic Kubernetes RBAC

Production Pattern:
├── Azure AD integration (cluster access)
├── Service Mesh (pod-to-pod security)
├── Kong Gateway (external access control)
└── Network policies (traffic isolation)
```

---

## **SECTION 2: Infrastructure Foundation**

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

#### **Shared Clusters** - Common Services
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

### Node Pool Architecture

**Control Plane Components (Azure Managed - NOT in System Pool):**
```
┌─────────────────┬──────────────────────────────────────┐
│ Location        │ Azure's managed infrastructure       │
│ Components      │ • API Server                        │
│                 │ • Scheduler                         │
│                 │ • Controller Manager                │
│                 │ • etcd                              │
│ Access          │ Via private endpoints (VPN required)│
│ Management      │ Fully managed by Azure              │
│ Resource Usage  │ Low (system overhead only)          │
└─────────────────┴──────────────────────────────────────┘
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

Each cluster contains two distinct node pools:

#### **System Pool** - Azure Managed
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
│ Instance Types  │ Standard VMs (consistent)           │
└─────────────────┴──────────────────────────────────────┘
```

#### **User Pool** - Spot.io Managed
```
User Pool Characteristics:
┌─────────────────┬──────────────────────────────────────┐
│ Management      │ Spot.io Ocean Console               │
│ Purpose         │ Application workloads                │
│ Components      │ • Pulse microservices               │
│                 │ • Application databases             │
│                 │ • Kong Gateway                      │
│                 │ • Service Mesh components           │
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

---

## Infrastructure as Code (Terraform)

### Repository Structure & Management

The complete cluster infrastructure is defined using **Terraform** in the `platform-infrastructure` repository:

```
C:\AI-Services\platform-infrastructure
├── azure/
│   └── k8s-cluster-infra/           # AKS cluster definitions
│       ├── main.tf                  # Primary resource definitions
│       ├── variables.tf             # Input variables
│       ├── terraform.tf             # Terraform & provider config
│       ├── outputs.tf               # Export values
│       ├── data.tf                  # Data source lookups
│       ├── locals.tf                # Computed local values
│       │
│       ├── tfvars/                  # Environment-specific values
│       │   ├── dev-core.tfvars      # DEV environment
│       │   ├── qa-core.tfvars       # QA environment
│       │   ├── int-core.tfvars      # INT Primary
│       │   ├── int-fa.tfvars        # INT Failover
│       │   ├── prod-core.tfvars     # PROD Primary
│       │   ├── prod-fa.tfvars       # PROD Failover
│       │   ├── shared-int.tfvars    # Shared INT
│       │   └── shared-prod.tfvars   # Shared PROD
│       │
│       └── backend/                 # Terraform state config
│           ├── dev-core.tfbackend   # DEV state location
│           ├── qa-core.tfbackend    # QA state location
│           ├── int-core.tfbackend   # INT Primary state
│           ├── int-fa.tfbackend     # INT Failover state
│           ├── prod-core.tfbackend  # PROD Primary state
│           ├── prod-fa.tfbackend    # PROD Failover state
│           ├── shared-int.tfbackend # Shared INT state
│           └── shared-prod.tfbackend# Shared PROD state
└── .harness/                        # Harness CI/CD pipelines
    └── Azure-K8S/                   # Deployment automation
```

## Cluster Access & Security

### Private Endpoint Architecture

Each cluster has ONE management endpoint (API Server gateway):

```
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
```

**Why Called "Management Endpoint"?**
- **Purpose**: Manages/controls the entire cluster
- **Gateway**: Single entry point to ALL Control Plane operations  
- **What flows through it**: kubectl commands, API calls, cluster administration

### VPN + Private Endpoint Flow

```
When you run: kubectl get pods

Step 1: Your workstation → (via GlobalProtect VPN)
Step 2: Private DNS resolves → 10.62.0.4 (DEV cluster)
Step 3: Private endpoint → API Server
Step 4: API Server queries → etcd (for pod data)
Step 5: API Server returns → pod list to you
```

---

## Service Types & Internal Communication

### Production Service Architecture Pattern

**From Our Study vs Production Reality:**

```
What We Studied (Single ClusterIP):
└── ClusterIP Service → Pod

Production Pattern (Dual ClusterIP):
├── dev-clientpatient-api-svc (ClusterIP: 10.234.241.80) → Standard K8s Service → Pods
└── dev-clientpatient-api-primary (ClusterIP: 10.234.241.251) → Kong Route Config
```

### Understanding the Dual Service Pattern

#### **Service 1: dev-clientpatient-api-svc (Standard ClusterIP)**

```yaml
# Created by: service.enabled: true in values.yaml
apiVersion: v1
kind: Service
metadata:
  name: dev-clientpatient-api-svc
  namespace: dev-cirrus-clientpatient
spec:
  type: ClusterIP
  clusterIP: 10.234.241.80
  ports:
  - port: 8080
    targetPort: 8080
    protocol: TCP
  selector:
    app: clientpatient-api
```

**Purpose:**
- Standard Kubernetes service discovery
- Internal pod-to-pod communication
- Load balancing to healthy API pods
- Service mesh integration point

#### **Service 2: dev-clientpatient-api-primary (Kong Route Configuration)**

```yaml
# Created by: ingress.routes.primary.enabled: true in values.yaml
apiVersion: v1
kind: Service
metadata:
  name: dev-clientpatient-api-primary
  namespace: dev-cirrus-clientpatient
  annotations:
    konghq.com/service-config: |
      path: /pims/clientpatient-api/
      backend_service: dev-clientpatient-api-svc
spec:
  type: ClusterIP
  clusterIP: 10.234.241.251
  ports:
  - port: 8080
    targetPort: 8080
    protocol: TCP
```

**Purpose:**
- Kong Gateway route configuration
- Tells Kong how to route external requests
- Contains path mapping and backend service info
- Authentication and rate limiting rules

### Complete Traffic Flow Architecture

```
External Request Flow:
https://gateway-dev.cvetgss.io/pims/clientpatient-api/api/v1/ping

1. Kong Gateway LoadBalancer (External) receives request
2. Kong Gateway looks up route in dev-clientpatient-api-primary (10.234.241.251)
3. Route config points to dev-clientpatient-api-svc (10.234.241.80)  
4. ClusterIP service load-balances to healthy API pods
5. API pod processes request and returns response

Internal Gateway Request Flow:
https://k8s-gateway-oss-internal-dev-us-c01.cvetgss.io/pims/clientpatient-api/api/v1/ping

1. VPN connection provides access to private network
2. Host file resolves internal gateway URL to 10.62.0.8
3. Internal Kong Gateway receives request
4. Kong Gateway looks up route in dev-clientpatient-api-primary (10.234.241.251)
5. Route config points to dev-clientpatient-api-svc (10.234.241.80)
6. ClusterIP service load-balances to healthy API pods
7. API pod processes request and returns response

Pod-to-Pod Internal Request Flow:
Another Pod → dev-clientpatient-api-svc (10.234.241.80) → API pods
```

### How This Connects to Our Study

**In Our Study:**
- One service per application
- Direct ClusterIP access
- Manual YAML management

**In Production:**
- Two services per application (standard + gateway config)
- Automated service creation via Harness templates

---

*This guide connects theoretical Kubernetes knowledge with real-world enterprise implementation patterns used in the Pulse platform.*