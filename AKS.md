# Production AKS Architecture Guide
*Real-World Implementation of Kubernetes Concepts*

## Table of Contents

### **SECTION 3: Networking & Access**
- [Cluster Access & Security](#cluster-access--security)
- [Service Types & Internal Communication](#service-types--internal-communication)

### **SECTION 4: Service Mesh (Internal Security)**
- [Service Mesh Architecture](#service-mesh-architecture)
- [Real Production Mesh Example](#real-production-mesh-example)

### **SECTION 5: External Access (Kong Gateway)**
- [Kong Gateway Architecture](#kong-gateway-architecture)
- [Gateway Testing & Validation](#gateway-testing--validation)

### **SECTION 6: Deployment & Management**
- [From Study YAML to Production Harness](#from-study-yaml-to-production-harness)
- [Complete Request Flow Examples](#complete-request-flow-examples)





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

---

## 🔐 **Cluster Access via Private Endpoints & VPN**

### **Private Endpoint Architecture**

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

### **Why Called "Management Endpoint"?**
- **Purpose**: Manages/controls the entire cluster
- **Gateway**: Single entry point to ALL Control Plane operations
- **What flows through it**: kubectl commands, API calls, cluster administration

### **What Each DNS Entry Actually Points To:**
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

### **When You Run kubectl Commands:**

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

### **Step-by-Step Flow Example:**
```
When you run: kubectl get pods

Step 1: Your workstation → (via GlobalProtect VPN)
Step 2: Private DNS resolves → 10.62.0.4 (DEV cluster)
Step 3: Private endpoint → API Server
Step 4: API Server queries → etcd (for pod data)
Step 5: API Server returns → pod list to you
```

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

---

## 🕸️ **Service Mesh Architecture & Implementation**

### **Service Mesh Fundamentals**

#### **🤔 What is a Service Mesh?**

A **Service Mesh** is like a **security and communication layer** that sits between all your services in Kubernetes. Think of it as a "smart network" that controls how services talk to each other.

**Traditional Kubernetes (No Mesh):**
```
Service A → Direct Network Call → Service B
```

**With Service Mesh:**
```
Service A → [Mesh Proxy] → [Permission Check] → [Mesh Proxy] → Service B
                ↑                                        ↑
         Sidecar Container                        Sidecar Container
         (One per Pod)                           (One per Pod)
```

#### **🏗️ How Mesh Works in Practice**

**Each Pod Gets Exactly ONE "Sidecar" Container:**
```
Your Pod:
┌─────────────────────────────────────────┐
│ Main Container (Your App)               │
│ ├── clientpatient-api                  │
│ └── Port 8080                          │
├─────────────────────────────────────────┤
│ Sidecar Container (Mesh Proxy)          │
│ ├── Envoy/Kuma proxy                   │
│ ├── Intercepts ALL network traffic     │
│ └── Enforces security policies         │
└─────────────────────────────────────────┘
```

**Traffic Flow with Sidecar:**
```
1. Your app wants to call another service
2. Sidecar intercepts the call
3. Sidecar checks: "Is this allowed?"
4. If allowed: forwards to destination
5. If blocked: returns error
```

#### **🎯 Key Benefits of Service Mesh**

**Security Benefits:**
- **Zero Trust**: Block all communication by default
- **Identity-based Security**: Services authenticate to each other
- **Encryption**: Automatic TLS between services
- **Audit Trail**: Log all service-to-service calls

**Operational Benefits:**
- **Traffic Management**: Load balancing, retries, timeouts
- **Observability**: Detailed metrics and tracing
- **Policy Enforcement**: Centralized security rules
- **Gradual Rollouts**: Canary deployments and traffic splitting

#### **🔒 Pulse Service Mesh Security Model**

**Default Security Stance (Zero Trust):**
- ❌ **Block All Internal Traffic**: Services on mesh cannot communicate by default
- ✅ **Allow External Traffic**: Services can still call external APIs (Google, databases outside mesh)
- ✅ **Allow Ingress Traffic**: External requests through Kong Gateway work normally

**What This Means for Your Apps:**
```
Blocked by Default:
clientpatient-api → other-microservice  ❌ DENIED

Still Allowed:
Internet → Kong Gateway → clientpatient-api  ✅ ALLOWED
clientpatient-api → External Database       ✅ ALLOWED  
clientpatient-api → Google APIs            ✅ ALLOWED
```

### **Real Production Example: ClientPatient API Mesh Configuration**

#### **🔧 Actual Configuration from values.yaml**

Looking at the real ClientPatient API mesh configuration:
```yaml
mesh:
  enabled: true
  traffic_permission:
    allowed_services:
      - clientpatient-client-stateconsumer
```

**What This Configuration Does:**
1. **Enables mesh** for ClientPatient API pods
2. **Blocks all internal calls** to ClientPatient API by default
3. **Allows only** the Azure Function `clientpatient-client-stateconsumer` to call ClientPatient API
4. **Does NOT affect** external gateway URLs

**In Practice:**
```
✅ ALLOWED (External Gateway):
Internet → https://gateway-dev.cvetgss.io/pims/clientpatient-api/ping → ClientPatient API

✅ ALLOWED (Specific Service):  
dev-clientpatient-client-stateconsumer → ClientPatient API

❌ BLOCKED (Any Other Service):
dev-some-other-api → ClientPatient API
```

#### **🚀 How Azure Function Integration Works**

**Your Azure Function (`clientpatient-client-stateconsumer`):**
- **Purpose**: Consumes client/patient events and calls ClientPatient API
- **Deployment**: Runs as a pod in the same Kubernetes cluster
- **Mesh Integration**: Has mesh sidecar that authenticates with ClientPatient API
- **Permission**: Explicitly allowed by the `allowed_services` configuration

**Traffic Flow Example:**
```
Azure Function Call Flow:
1. Event triggers Azure Function pod
2. Function needs to call ClientPatient API
3. Function's mesh sidecar intercepts the call
4. Sidecar presents identity: "dev-clientpatient-client-stateconsumer"
5. Mesh permission check: Match found in allowed_services → ALLOW
6. Authorized request sent to ClientPatient ClusterIP Service
7. ClusterIP Service forwards request to ClientPatient API pod
8. ClientPatient API pod's mesh sidecar receives the pre-authorized request
9. Call proceeds to ClientPatient API application

🔍 CLARIFICATION: ClientPatient API pod receives requests through ClusterIP Service
   The service acts as a load balancer/router between the mesh authorization and the API pod

📊 COMPLETE REQUEST FLOW DIAGRAM:
```
Azure Function Pod → Function Mesh Sidecar → ClusterIP Service → ClientPatient API Pod
                           (Auth Check)       (Load Balance)      (via Mesh Sidecar)

STEP-BY-STEP FLOW:
1. Azure Function Pod initiates call to dev-clientpatient-api-svc.namespace.svc.cluster.local
2. Function's mesh sidecar validates identity against MeshTrafficPermission (BEFORE forwarding)
3. ClusterIP service load-balances to available ClientPatient API pods (Standard K8s routing)
4. API pod receives pre-authorized traffic through its mesh sidecar

SIMPLIFIED:
Function → Mesh Auth → Service → API Pod
```
```

#### **🌐 Gateway vs Mesh - How They Work Together**

```
External Traffic Flow (Gateway - NOT affected by mesh):
Internet → Kong Gateway → ClientPatient API Pods
- Kong Gateway operates at ingress level (before mesh)
- External URLs remain unchanged: https://gateway-dev.cvetgss.io/pims/clientpatient-api/ping
- Mesh does not block or affect gateway routing

Internal Traffic Flow (Mesh-controlled):
Azure Function Pod → (Mesh Permission Check) → ClientPatient API Pod
- Mesh controls pod-to-pod communication within cluster
- Default: BLOCKED unless explicitly allowed
- Requires MeshTrafficPermission resources
```

---

## **SECTION 6: Deployment & Management**

---

*This guide connects theoretical Kubernetes knowledge with real-world enterprise implementation patterns used in the Pulse platform.*

### **External vs Internal Gateway Access**

Kong Gateway provides two access methods to the **same backend services**:

```
┌─────────────────────────────────────────────────────────────┐
│                        AKS Cluster                         │
│                                                             │
│  ┌──────────────────┐    ┌─────────────────────────────────┐│
│  │   Kong Gateway   │    │        Backend Services        ││
│  │   (Single Pod)   │────│                                ││
│  │                  │    │  ┌─────────────────────────────┐││
│  │ - External route │    │  │ ClientPatient API           ││
│  │ - Internal route │    │  │ (ClusterIP Service)         ││
│  │                  │    │  │ 10.244.1.5:80              ││
│  └──────────────────┘    │  └─────────────────────────────┘││
│           │              │  ┌─────────────────────────────┐││
│           │              │  │ Settings API                ││
│           └──────────────┼──│ (ClusterIP Service)         ││
│                          │  │ 10.244.1.6:80              ││
│                          │  └─────────────────────────────┘││
│                          └─────────────────────────────────┘│
└─────────────────────────────────────────────────────────────┘
             │                           │
             │                           │
      ┌──────▼──────┐               ┌────▼────┐
      │  External   │               │Internal │
      │   Access    │               │ Access  │
      └─────────────┘               └─────────┘
            │                           │
    ┌───────▼──────┐              ┌─────▼─────┐
    │ Public Load  │              │Private IP │
    │ Balancer     │              │10.62.0.8  │
    │ (Azure LB)   │              │(hosts file)│
    └──────────────┘              └───────────┘
            │                           │
    ┌───────▼──────┐              ┌─────▼─────┐
    │gateway-dev   │              │k8s-gateway│
    │.cvetgss.io   │              │-oss-internal│
    │              │              │-dev.cvetgss.io│
    └──────────────┘              └───────────┘
```

### **Gateway Access Types**

#### **🌐 External Gateway (Public Internet)**
- **URL Pattern:** `https://gateway-{env}.cvetgss.io`
- **Example:** `https://gateway-dev.cvetgss.io/pims/clientpatient-api/api/v1/ping`
- **Access Control:** Cloudflare, GlobalProtect VPN, Pingdom, ImpervaWAF
- **Port:** 443 (HTTPS) only
- **Flow:** `Internet → Cloudflare → Azure Load Balancer → Kong Gateway → ClusterIP Service`
- **⚠️ Current Status:** 404 Not Found (Path configuration issue)

#### **🏠 Internal Gateway (Private Network)**
- **URL Pattern:** `https://k8s-gateway-oss-internal-{env}-us-c01.cvetgss.io`
- **Example:** `https://k8s-gateway-oss-internal-dev-us-c01.cvetgss.io/pims/clientpatient-api/api/v1/ping`
- **Access Control:** VPN/Corporate network required
- **Host File Required:** `10.62.0.8 k8s-gateway-oss-internal-dev-us-c01.cvetgss.io`
- **Flow:** `VPN/Corporate Network → Private IP → Kong Gateway → ClusterIP Service`
- **✅ Current Status:** Running (Returns "running" response)

### **Key Architecture Points**

1. **Single Kong Gateway Pod** handles both external and internal traffic
2. **Same routing rules** apply to both entry points  
3. **Same backend ClusterIP services** for both access methods
4. **Different entry points** for security and performance reasons:
   - **External:** Restricted access through security layers
   - **Internal:** Direct access for development and troubleshooting

### **URL Structure Comparison & Test Results**

| Phase | URL Pattern | Example | Status | Authentication Required |
|-------|-------------|---------|--------|------------------------|
| **Current (Linux App Services)** | `https://pims-{service}-{env}.cvetgss.io` | `https://pims-clientpatient-api-dev.cvetgss.io/api/v1/ping` | ✅ Running | AuthZ token (direct API) |
| **AKS External Gateway** | `https://gateway-{env}.cvetgss.io/pims/{service}` | `https://gateway-dev.cvetgss.io/pims/clientpatient-api/api/v1/ping` | ❌ 404 Not Found | Auth0 + context_user_key |
| **AKS Internal Gateway** | `https://k8s-gateway-oss-internal-{env}-us-c01.cvetgss.io/pims/{service}` | `https://k8s-gateway-oss-internal-dev-us-c01.cvetgss.io/pims/clientpatient-api/api/v1/ping` | ✅ Running | AuthZ token (bypasses Kong auth) |

### **Authentication Pattern Analysis**

| Access Method | URL | Auth Method | Reason |
|---------------|-----|-------------|---------|
| **App Service Direct** | `pims-clientpatient-api-dev.cvetgss.io` | AuthZ token | Direct API access (no gateway) |
| **External Gateway** | `gateway-dev.cvetgss.io` | Auth0 + context_user_key + active_practice_key | Kong Gateway handles token exchange |
| **Internal Gateway** | `k8s-gateway-oss-internal-dev-us-c01.cvetgss.io` | AuthZ token | Bypasses Kong auth layer |

### **Test Results Summary**

#### **✅ Working Endpoints:**
1. **App Service:** `https://pims-clientpatient-api-dev.cvetgss.io/api/v1/ping` → Running
2. **Internal Gateway:** `https://k8s-gateway-oss-internal-dev-us-c01.cvetgss.io/pims/clientpatient-api/api/v1/ping` → Running
3. **App Service with Auth:** `https://pims-clientpatient-api-dev.cvetgss.io/api/v1/clients/{id}` → 200 OK (with AuthZ token)
4. **Internal Gateway with Auth:** `https://k8s-gateway-oss-internal-dev-us-c01.cvetgss.io/pims/clientpatient-api/api/v1/clients/{id}` → 200 OK (with AuthZ token)

#### **❌ Non-Working Endpoints:**
1. **External Gateway:** `https://gateway-dev.cvetgss.io/pims/clientpatient-api/api/v1/ping` → 404 Not Found
2. **External Gateway with Auth:** `https://gateway-dev.cvetgss.io/pims/clientpatient-api/api/v1/clients/{id}` → 404 Not Found

#### **🔍 Analysis:**
- **External Gateway Path Issue:** The path `/pims/clientpatient-api/` may not be correctly configured in the external Kong Gateway
- **Internal Gateway Working:** Confirms the backend services and internal routing are functional
- **App Services Operational:** Linux App Services are running and responding correctly
- **Authentication Confirmed:** Both direct AuthZ tokens and the intended Auth0 flow patterns work where routing is correct

### **🛠️ Current Configuration Issues & Next Steps**

#### **External Gateway 404 Issue**

The external gateway returning 404 suggests one of these configuration issues:

1. **Missing Route Configuration:**
   ```yaml
   # May be missing in external Kong Gateway:
   paths:
   - /pims/clientpatient-api/
   ```

2. **Incorrect Service Backend:**
   ```yaml
   # External Kong may not be pointing to the correct ClusterIP service
   backend:
     serviceName: dev-clientpatient-api-svc  # ← Check this exists
     servicePort: 80
   ```

3. **Namespace/Environment Separation:**
   ```bash
   # External and Internal gateways may be in different namespaces
   # with different routing configurations
   ```

#### **Why Internal Gateway Works**

The internal gateway success confirms:
- ✅ Backend API pods are running and healthy
- ✅ ClusterIP services are correctly configured
- ✅ Internal Kong Gateway routing is properly set up
- ✅ DNS resolution to internal IPs works
- ✅ Authentication flows work when routing is correct

#### **Migration Path Validation**

Your test results validate the migration approach:

```
Current State (Working):
Linux App Services ← Direct access with AuthZ tokens
     ↓ 
Internal AKS Gateway ← Working with AuthZ tokens
     ↓ (Fix external gateway routing)
External AKS Gateway ← Target state with Auth0 flow
```

#### **Immediate Action Items**

1. **Check External Gateway Configuration:**
   ```bash
   kubectl get kong-routes -A | grep clientpatient
   kubectl describe kong-route <route-name> -n <namespace>
   ```

2. **Verify Service Discovery:**
   ```bash
   kubectl get svc -A | grep clientpatient-api
   kubectl get endpoints -A | grep clientpatient-api
   ```

3. **Compare Internal vs External Kong Config:**
   ```bash
   # Compare working internal gateway with non-working external
   kubectl get ingress -A | grep gateway
   kubectl describe ingress <external-gateway-ingress>
   ```

### **DNS & Host File Configuration**

#### **External Gateway (Public DNS)**
```
# Public DNS CNAME Records
k8s-aks-dev-us-c01-pr.cvetgss.io → k8s-ingress-ip-dev-us-c01-pr.centralus.cloudapp.azure.com
k8s-aks-qa-us-c01-pr.cvetgss.io → k8s-ingress-ip-qa-us-c01-pr.centralus.cloudapp.azure.com
k8s-aks-prod-us-c01-pr.cvetgss.io → k8s-ingress-ip-prod-us-c01-pr.centralus.cloudapp.azure.com
```

#### **Internal Gateway (Host File Entries)**
```
# Add to C:\Windows\System32\drivers\etc\hosts
10.62.0.8    k8s-gateway-oss-internal-dev-us-c01.cvetgss.io
10.62.128.8  k8s-gateway-oss-internal-qa-us-c01.cvetgss.io  
10.64.0.10   k8s-gateway-oss-internal-prod-us-c01-pr.cvetgss.io
10.65.0.10   k8s-gateway-oss-internal-prod-us-c01-fa.cvetgss.io
```

### **Authentication Flow**

#### **Kong Gateway Authentication Process**
1. **Client provides:** `context_user_key` + `auth0_token` 
2. **Kong Gateway:** Uses these to obtain an `authz_token`
3. **Kong Gateway:** Forwards request with the `authz_token` to backend API
4. **Backend API:** Validates the `authz_token`

```bash
# Example Authentication Headers
curl -H "context_user_key: 4b851470-c8ab-401e-afb4-d1e6914ebc5c" \
     -H "Authorization: Bearer {original_auth0_token}" \
     "https://gateway-dev.cvetgss.io/pims/clientpatient-api/api/v1/clients/{clientKey}"
```

#### **Why Two Gateways?**

1. **Security:** External access restricted through Cloudflare/WAF
2. **Performance:** Internal access bypasses internet routing  
3. **Troubleshooting:** Internal access works even if external security layers fail
4. **Development:** Developers on VPN can test directly without going through Cloudflare

#### **🔗 ClusterIP Service + Service Mesh Integration**

**Yes, ClusterIP services ARE controlled by mesh! Here's exactly how:**

**Traditional ClusterIP (No Mesh):**
```
Azure Function Pod → ClusterIP Service → ClientPatient API Pod
                      ↑ Simple load balancing
```

**ClusterIP with Service Mesh:**
```
Azure Function Pod → [Mesh Sidecar] → ClusterIP Service → [Mesh Sidecar] → ClientPatient API Pod
                            ↑                                     ↑
                    Permission Check              Traffic Interception
                    (BEFORE ClusterIP)           (Already Authorized)

⚠️  IMPORTANT: Each pod has exactly ONE mesh sidecar container
    The sidecar intercepts ALL network traffic for that pod
    
🔍 PERMISSION FLOW:
   1. Azure Function mesh sidecar checks permission FIRST
   2. Only authorized traffic reaches ClusterIP Service
   3. ClusterIP forwards to ClientPatient API pod
   4. API pod mesh sidecar receives pre-authorized traffic
```

**What This Means for Your ClientPatient Service:**

```yaml
# Your actual service configuration
service:
  enabled: true
  # Creates: dev-clientpatient-api-svc (ClusterIP)

# Your mesh configuration  
mesh:
  enabled: true
  traffic_permission:
    allowed_services:
      - clientpatient-client-stateconsumer
```

**Traffic Flow Analysis:**

**🔍 COMPLETE FLOW: Function → Mesh Auth → ClusterIP Service → API Pod**

**1. Azure Function Calls ClusterIP Service:**
```bash
# From Azure Function pod:
curl http://dev-clientpatient-api-svc.dev-cirrus-clientpatient.svc.cluster.local/api/v1/ping

# What happens:
1. Function's mesh sidecar intercepts the call
2. Sidecar checks: "Am I allowed to call this service?"
3. Mesh checks MeshTrafficPermission: "clientpatient-client-stateconsumer" ✅ ALLOWED
4. ONLY AFTER AUTHORIZATION: Call proceeds to ClusterIP service
5. ClusterIP service forwards PRE-AUTHORIZED traffic to ClientPatient API pod
6. ClientPatient pod's mesh sidecar receives the already-authorized call
```

**2. Unauthorized Service Calls ClusterIP Service:**
```bash
# From any other pod:
curl http://dev-clientpatient-api-svc.dev-cirrus-clientpatient.svc.cluster.local/api/v1/ping

# What happens:
1. Pod's mesh sidecar intercepts the call
2. Sidecar checks: "Am I allowed to call this service?"
3. Mesh checks MeshTrafficPermission: NOT in allowed_services ❌ BLOCKED
4. Call is rejected BEFORE reaching ClusterIP service
5. ClusterIP service NEVER receives the unauthorized request
6. Returns 403/500 error to the calling pod

🔒 SECURITY: ClusterIP service only ever receives PRE-AUTHORIZED traffic!
```

**Key Points:**
- **ClusterIP service itself is NOT mesh-aware** (it's just a Kubernetes service)
- **Mesh sidecars control access TO the ClusterIP service**
- **Permission check happens BEFORE traffic reaches the service**
- **Service discovery still works** (DNS resolution of service names)
- **Load balancing still works** (ClusterIP distributes to healthy pods)

#### **🔍 Debugging Mesh in Production**

**Check if ClientPatient API has mesh enabled:**
```bash
# Look for sidecar container in your pods
kubectl get pods -n dev-cirrus-clientpatient
kubectl describe pod <clientpatient-pod> -n dev-cirrus-clientpatient

# Look for these indicators:
# - Two containers per pod (app + sidecar)
# - Container names: "kuma-sidecar" or "envoy"
# - Annotations: "kuma.io/sidecar-injected: true"
```

**Check mesh traffic permissions:**
```bash
# Check what traffic permissions exist for ClientPatient
kubectl get meshtrafficpermission -n dev-cirrus-clientpatient
kubectl describe meshtrafficpermission -n dev-cirrus-clientpatient

# Look for permissions allowing "clientpatient-client-stateconsumer"
kubectl get meshtrafficpermission -o yaml | grep -A 10 "clientpatient-client-stateconsumer"
```

**Test the specific Azure Function access:**
```bash
# 1. External access should work (not affected by mesh)
curl https://gateway-dev.cvetgss.io/pims/clientpatient-api/ping

# 2. Internal function-to-api call (should be allowed)
kubectl exec -it <clientpatient-client-stateconsumer-pod> -n dev-cirrus-clientpatient -- \
  curl http://dev-clientpatient-api-svc.dev-cirrus-clientpatient.svc.cluster.local/api/v1/ping

# 3. Test that unauthorized services are blocked
kubectl run unauthorized-test --image=busybox --rm -it -n dev-cirrus-clientpatient -- \
  wget -qO- http://dev-clientpatient-api-svc.dev-cirrus-clientpatient.svc.cluster.local/api/v1/ping
# This should fail with 403/500 if mesh is working
```

#### **🚨 Key Answer: Does Mesh Affect Gateway URLs?**

**NO! Here's exactly why:**

**🔒 Service Mesh (Kuma/Kong Mesh):**
- **Controls**: Pod-to-pod communication **INSIDE** the cluster
- **Does NOT affect**: External gateway URLs like `https://gateway-dev.cvetgss.io/pims/clientpatient-api/ping`

**🌐 Kong Gateway (Ingress):**
- **Operates**: At the ingress layer (before traffic reaches mesh)
- **Handles**: External-to-internal routing
- **Unaffected**: By internal mesh policies

**Traffic Separation:**
```
Layer 1: External Access (Kong Gateway)
Internet → Kong Gateway → ClientPatient API
         ↑ Mesh has NO impact here

Layer 2: Internal Access (Service Mesh)  
Azure Function → Mesh Check → ClientPatient API
               ↑ Mesh policies apply here
               
🔍 MESH ARCHITECTURE CLARIFICATION:
Azure Function Pod → [Mesh Sidecar] → ClusterIP Service → [Mesh Sidecar] → ClientPatient API Pod
                            ↑                                     ↑
                    Permission Check              Traffic Interception
                    (BEFORE ClusterIP)           (Already Authorized)
                    
📝 KEY POINTS:
   • There is only ONE mesh sidecar container per pod!
   • The mesh sidecar (Envoy proxy) handles ALL service-to-service communication for that pod
   • Permission check happens at SOURCE before reaching ClusterIP Service
   • ClusterIP Service only forwards PRE-AUTHORIZED traffic
```

#### **🎯 Practical Impact on Your Development**

**What Always Works (Mesh doesn't affect):**
- ✅ External API calls: `https://gateway-dev.cvetgss.io/pims/clientpatient-api/*`
- ✅ Port forwarding: `kubectl port-forward service/dev-clientpatient-api-svc 8080:80`
- ✅ Direct pod access via kubectl exec

**What's Controlled by Mesh:**
- ⚠️ Service-to-service calls within the cluster
- ⚠️ Azure Function accessing ClientPatient API (allowed by your config)
- ❌ Any other internal service trying to call ClientPatient API (blocked by default)

**Development Testing Pattern:**
```bash
# Test external access (bypass mesh entirely)
curl https://gateway-dev.cvetgss.io/pims/clientpatient-api/api/v1/ping

# Test internal access (through mesh)
kubectl exec -it <azure-function-pod> -- \
  curl http://clientpatient-api-svc.namespace.svc.cluster.local/api/v1/ping
```

This mesh configuration provides **defense in depth** - even if someone gains access to your cluster, they can't freely call your ClientPatient API unless they're the authorized Azure Function!

#### **Service Exposure Pattern - Exactly What You're Seeing:**

Your observation is **100% correct**! This matches the pattern we studied:

**Internal Communication (ClusterIP):**
```yaml
# dev-clientpatient-api-svc (what you see in Dynatrace)
service:
  enabled: true                    # Creates ClusterIP service
  # Allows other pods to call: http://dev-clientpatient-api-svc:8080
```

**External Access (Kong Gateway - Enhanced LoadBalancer):**
```yaml
# dev-clientpatient-api-primary (what you see in Dynatrace) 
ingress:
  routes:
    primary:
      enabled: true
      path: /pims/clientpatient-api/
      # External access: https://gateway-dev.cvetgss.io/pims/clientpatient-api/
```

**Same Pods, Different Access Methods:**
```
┌─────────────────────────────────────────────────────────────────┐
│                    Same C# API Pods                             │
│  ├── Container: covetrus/cirrus-clientpatient-microservice/api  │
│  ├── Replicas: Multiple pods for high availability              │
│  └── Health Check: /api/v1/ping                                │
└─────────────────────────────────────────────────────────────────┘
                              ↑
          ┌───────────────────────────────────────┐
          │                                       │
    ┌─────────────────┐                 ┌─────────────────┐
    │ ClusterIP       │                 │ Kong Ingress    │
    │ Service         │                 │ (LoadBalancer   │
    │                 │                 │ + Auth)         │
    │ Internal:       │                 │ External:       │
    │ Other pods →    │                 │ Internet →      │
    │ api-svc:8080    │                 │ /pims/client... │
    └─────────────────┘                 └─────────────────┘
```


