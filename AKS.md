# Production AKS Architecture Guide
*Real-World Implementation of Kubernetes Concepts*

## Table of Contents

### **SECTION 1: Foundation Concepts**
- [What We Studied vs Production Reality](#what-we-studied-vs-production-reality)

### **SECTION 2: Infrastructure Foundation**  
- [Cluster Architecture Overview](#cluster-architecture-overview)
- [Infrastructure as Code (Terraform)](#infrastructure-as-code-terraform)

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

---

## **SECTION 1: Foundation Concepts**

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

Internal Request Flow:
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

## **SECTION 4: Service Mesh (Internal Security)**

## Service Mesh Architecture

### What is Service Mesh?

A **Service Mesh** is a security and communication layer that sits between services in Kubernetes. Think of it as a "smart network" that controls how services talk to each other.

**Traditional Kubernetes (No Mesh):**
```
Service A → Direct Network Call → Service B
```

**With Service Mesh:**
```
Service A → [Mesh Sidecar] → [Permission Check] → [Mesh Sidecar] → Service B
                ↑                                        ↑
         Sidecar Container                        Sidecar Container
         (One per Pod)                           (One per Pod)
```

### Sidecar Pattern Implementation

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

### Zero Trust Security Model

**Default Security Stance:**
- ❌ **Block All Internal Traffic**: Services on mesh cannot communicate by default
- ✅ **Allow External Traffic**: Services can still call external APIs (Google, databases outside mesh)
- ✅ **Allow Ingress Traffic**: External requests through Kong Gateway work normally

**What This Means:**
```
Blocked by Default:
clientpatient-api → other-microservice  ❌ DENIED

Still Allowed:
Internet → Kong Gateway → clientpatient-api  ✅ ALLOWED
clientpatient-api → External Database       ✅ ALLOWED  
clientpatient-api → Google APIs            ✅ ALLOWED
```

---

## Real Production Mesh Example

### ClientPatient API Mesh Configuration

**Actual Configuration from values.yaml:**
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

### How Mesh Integrates with Your Services

**Service Mesh + ClusterIP Integration:**

```
Azure Function Call Flow:
1. Event triggers Azure Function pod
2. Function needs to call ClientPatient API
3. Function's mesh sidecar intercepts the call
4. Sidecar presents identity: "dev-clientpatient-client-stateconsumer"
5. Mesh permission check: Match found in allowed_services → ALLOW
6. Authorized request sent to dev-clientpatient-api-svc (10.234.241.80)
7. ClusterIP Service forwards request to ClientPatient API pod
8. ClientPatient API pod's mesh sidecar receives the pre-authorized request
9. Call proceeds to ClientPatient API application

🔍 CLARIFICATION: The ClusterIP service (dev-clientpatient-api-svc) acts as a 
   load balancer/router between the mesh authorization and the API pods
```

### Mesh vs Gateway - How They Work Together

**External Traffic Flow (Gateway - NOT affected by mesh):**
```
Internet → Kong Gateway → dev-clientpatient-api-primary → dev-clientpatient-api-svc → API Pods
- Kong Gateway operates at ingress level (before mesh)
- External URLs remain unchanged: https://gateway-dev.cvetgss.io/pims/clientpatient-api/ping
- Mesh does not block or affect gateway routing
```

**Internal Traffic Flow (Mesh-controlled):**
```
Azure Function Pod → [Mesh Permission Check] → dev-clientpatient-api-svc → API Pods
- Mesh controls pod-to-pod communication within cluster
- Default: BLOCKED unless explicitly allowed
- Requires MeshTrafficPermission resources
```

## Kong Gateway Architecture

### External vs Internal Gateway Access

Kong Gateway provides two access methods to the **same backend services**:

```
┌─────────────────────────────────────────────────────────────┐
│                        AKS Cluster                         │
│                                                             │
│  ┌──────────────────┐    ┌─────────────────────────────────┐│
│  │   Kong Gateway   │    │        Backend Services        ││
│  │   (LoadBalancer) │────│                                ││
│  │                  │    │  ┌─────────────────────────────┐││
│  │ Routes via       │    │  │dev-clientpatient-api-primary││
│  │ route configs    │    │  │(Kong Route: 10.234.241.251)││
│  │                  │    │  └─────────────────────────────┘││
│  └──────────────────┘    │             │                  ││
│                          │             ▼                  ││
│                          │  ┌─────────────────────────────┐││
│                          │  │dev-clientpatient-api-svc    ││
│                          │  │(ClusterIP: 10.234.241.80)  ││
│                          │  └─────────────────────────────┘││
│                          │             │                  ││
│                          │             ▼                  ││
│                          │  ┌─────────────────────────────┐││
│                          │  │ClientPatient API Pods       ││
│                          │  │(Your actual application)    ││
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

### Gateway Access Types

#### **🌐 External Gateway (Public Internet)**
- **URL Pattern:** `https://gateway-{env}.cvetgss.io`
- **Example:** `https://gateway-dev.cvetgss.io/pims/clientpatient-api/api/v1/ping`
- **Access Control:** Cloudflare, GlobalProtect VPN, Pingdom, ImpervaWAF
- **Port:** 443 (HTTPS) only
- **Flow:** `Internet → Cloudflare → Azure Load Balancer → Kong Gateway → dev-clientpatient-api-primary → dev-clientpatient-api-svc`
- **⚠️ Current Status:** 404 Not Found (Path configuration issue)

#### **🏠 Internal Gateway (Private Network)**
- **URL Pattern:** `https://k8s-gateway-oss-internal-{env}-us-c01.cvetgss.io`
- **Example:** `https://k8s-gateway-oss-internal-dev-us-c01.cvetgss.io/pims/clientpatient-api/api/v1/ping`
- **Access Control:** VPN/Corporate network required
- **Host File Required:** `10.62.0.8 k8s-gateway-oss-internal-dev-us-c01.cvetgss.io`
- **Flow:** `VPN/Corporate Network → Private IP → Kong Gateway → dev-clientpatient-api-primary → dev-clientpatient-api-svc`
- **✅ Current Status:** Running (Returns "running" response)

### Complete Traffic Flow with Your Services

```
External Request:
https://gateway-dev.cvetgss.io/pims/clientpatient-api/api/v1/ping

1. Kong Gateway LoadBalancer receives request
2. Kong Gateway looks up route configuration in dev-clientpatient-api-primary (10.234.241.251)
3. Route config says: "Forward to dev-clientpatient-api-svc"  
4. Kong Gateway forwards to dev-clientpatient-api-svc (10.234.241.80:8080)
5. ClusterIP service load-balances to healthy API pods
6. API pod processes request and returns response
```

---

## Gateway Testing & Validation

### Current Test Results Summary

| Access Method | URL | Status | Authentication |
|---------------|-----|--------|----------------|
| **App Service Direct** | `pims-clientpatient-api-dev.cvetgss.io` | ✅ Running | AuthZ token |
| **Internal Gateway** | `k8s-gateway-oss-internal-dev-us-c01.cvetgss.io` | ✅ Running | AuthZ token |
| **External Gateway** | `gateway-dev.cvetgss.io` | ❌ 404 Not Found | Auth0 + context_user_key |

### Testing Configuration

**Postman Setup (Internal Gateway - Working):**
```
Method: GET
URL: https://k8s-gateway-oss-internal-dev-us-c01.cvetgss.io/pims/clientpatient-api/api/v1/ping

Prerequisites:
1. Connect to GlobalProtect VPN
2. Add to hosts file: 10.62.0.8 k8s-gateway-oss-internal-dev-us-c01.cvetgss.io

Headers:
├── Authorization: Bearer <authz-token>
├── Content-Type: application/json
└── Accept: application/json
```

**External Gateway Issue Analysis:**
The external gateway returning 404 suggests the path `/pims/clientpatient-api/` may not be correctly configured in the external Kong Gateway route configuration (`dev-clientpatient-api-primary`).

## From Study YAML to Production Harness

### Evolution of Deployment Approaches

**What We Studied vs Production Implementation:**

| **Method** | **YAML Type** | **Management** | **Used In** | **Pulse Uses** |
|------------|---------------|----------------|-------------|----------------|
| kubectl apply | Raw K8s YAML | Manual | Learning/Testing | ✅ Emergency Only |
| Helm Charts | Templated YAML | Semi-automated | Mid-size teams | ❌ Replaced |
| GitOps (ArgoCD) | Declarative | Automated | Large teams | ❌ Built into Harness |
| Harness | Templated YAML | Enterprise CI/CD | Production | ✅ Primary |

### How Harness Creates Your Services

**Your services are created by this configuration:**

```yaml
# values.yaml (Base configuration)
service:
  enabled: true                    # Creates: dev-clientpatient-api-svc

ingress:
  routes:
    primary:
      enabled: true                # Creates: dev-clientpatient-api-primary
      path: /pims/clientpatient-api/
```

**Template Processing Flow:**
```
values.yaml Configuration:
  ↓
Harness Template Engine:
  ↓
Generated Kubernetes YAML:

# From service.enabled: true
apiVersion: v1
kind: Service
metadata:
  name: dev-clientpatient-api-svc
spec:
  type: ClusterIP
  clusterIP: 10.234.241.80
  ports:
  - port: 8080
  selector:
    app: clientpatient-api

---
# From ingress.routes.primary.enabled: true  
apiVersion: v1
kind: Service
metadata:
  name: dev-clientpatient-api-primary
  annotations:
    konghq.com/plugins: "rate-limiting, auth"
spec:
  type: ClusterIP
  clusterIP: 10.234.241.251
  ports:
  - port: 8080
```

### Environment Management

**How Different Environments Work:**

```
Base Configuration (values.yaml):
├── service.enabled: true
├── ingress.routes.primary.enabled: true
└── container.image: "clientpatient-api"

Environment Overrides:
├── DEV: Uses latest image, debug logging
├── QA: Uses tested image, normal logging  
├── PROD: Uses stable image, minimal logging, more replicas
```

---

## Complete Request Flow Examples

### Example 1: External Request (When Working)

```
User Request → Kong Gateway → Your Services:

1. Browser/Postman: https://gateway-dev.cvetgss.io/pims/clientpatient-api/api/v1/ping
2. DNS Resolution: gateway-dev.cvetgss.io → Azure Load Balancer
3. Kong Gateway LoadBalancer: Receives HTTPS request
4. Kong Route Lookup: Checks dev-clientpatient-api-primary (10.234.241.251)
5. Route Config: "Path /pims/clientpatient-api/ → Forward to dev-clientpatient-api-svc"
6. Forward Request: Kong → dev-clientpatient-api-svc (10.234.241.80:8080)
7. ClusterIP Service: Load balances to healthy API pods
8. API Pod: Processes /api/v1/ping and returns "running"
9. Response Chain: API Pod → ClusterIP → Kong → Load Balancer → User
```

### Example 2: Internal Service-to-Service (with Mesh)

```
Azure Function → ClientPatient API:

1. Function Pod: Needs to call ClientPatient API
2. Function Mesh Sidecar: Intercepts outbound call
3. Mesh Permission Check: "Is dev-clientpatient-client-stateconsumer allowed?"
4. Permission Result: ✅ Found in allowed_services list
5. Authorized Forward: Function → dev-clientpatient-api-svc (10.234.241.80)
6. ClusterIP Service: Load balances to API pods
7. API Mesh Sidecar: Receives pre-authorized request
8. API Pod: Processes request
9. Response Chain: API Pod → ClusterIP → Function Pod
```

### Example 3: Blocked Internal Request (Mesh Security)

```
Unauthorized Service → ClientPatient API:

1. Random Pod: Tries to call ClientPatient API
2. Pod Mesh Sidecar: Intercepts outbound call
3. Mesh Permission Check: "Is this pod allowed?"
4. Permission Result: ❌ NOT found in allowed_services list
5. Request Blocked: Sidecar returns 403/500 error
6. ClusterIP Service: Never receives the request
7. Error Response: Pod receives "Access Denied"
```

### Key Architecture Insights

**Why This Design Works:**
1. **Security**: Mesh blocks unauthorized internal access
2. **Flexibility**: External access through Kong Gateway
3. **Scalability**: ClusterIP services handle load balancing
4. **Observability**: Each layer provides monitoring and logging
5. **Environment Management**: Harness handles configuration across environments

**How It Connects to Our Study:**
- **ClusterIP Services**: Same concept, but dual services for different purposes
- **Load Balancing**: Same Kubernetes mechanisms, enhanced with Kong Gateway
- **Security**: Added service mesh layer on top of basic Kubernetes security
- **Deployment**: Automated through Harness instead of manual kubectl

---

*This guide demonstrates how foundational Kubernetes concepts scale to enterprise production environments with additional layers for security, routing, and operational management.*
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

## 🌐 **Kong Gateway Architecture**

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



---

## 🏗️ **Terraform Infrastructure Implementation**

### **⚠️ Important Scope Clarification**

**What Terraform Does:**
- **Creates the cluster infrastructure** (AKS cluster, node pools, networking)
- **Sets up the foundation** where your applications will run
- **Configures security** (private endpoints, RBAC, network policies)

**What Terraform Does NOT Do:**
- **Deploy applications** (your Pulse microservices)
- **Create Kubernetes objects** (Deployments, Services, ConfigMaps)
- **Manage application lifecycle** (updates, rollbacks, scaling)

```
Infrastructure vs Application Deployment:
┌─────────────────────────────────────────────────────────────────┐
│                    Terraform (Infrastructure)                   │
│  ├── Creates AKS cluster                                       │
│  ├── Sets up node pools (system + user)                       │
│  ├── Configures networking (private endpoints, subnets)        │
│  ├── Sets up security (RBAC, identity)                        │
│  └── Provisions monitoring (Log Analytics, etc.)              │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│             Application Deployment (Separate Process)           │
│  ├── YAML Manifests (Deployments, Services, Ingress)          │
│  ├── Helm Charts (templated Kubernetes resources)             │
│  ├── GitOps (Argo CD, Flux for continuous deployment)         │
│  └── CI/CD Pipelines (Azure DevOps, GitHub Actions)           │
└─────────────────────────────────────────────────────────────────┘
```

### **Repository Structure Deep Dive**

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

### **Terraform File Breakdown**

#### **main.tf - Primary Infrastructure**
```hcl
# AKS Cluster Definition
resource "azurerm_kubernetes_cluster" "pulse_cluster" {
  name                = var.cluster_name
  location           = var.location
  resource_group_name = var.resource_group_name
  dns_prefix         = var.dns_prefix

  # System Node Pool (Azure Managed)
  default_node_pool {
    name                = "system"
    node_count         = var.system_node_count
    vm_size           = var.system_vm_size
    type              = "SystemPool"
    availability_zones = var.availability_zones
    
    # Ensure system components only
    only_critical_addons_enabled = true
  }

  # Azure AD Integration
  azure_active_directory_role_based_access_control {
    managed                = true
    admin_group_object_ids = var.admin_group_object_ids
    azure_rbac_enabled     = true
  }

  # Private Cluster Configuration
  private_cluster_enabled             = true
  private_cluster_public_fqdn_enabled = false
  private_dns_zone_id                = var.private_dns_zone_id

  # Network Configuration
  network_profile {
    network_plugin    = "azure"
    network_policy    = "azure"
    dns_service_ip    = var.dns_service_ip
    service_cidr      = var.service_cidr
  }

  identity {
    type = "SystemAssigned"
  }

  tags = local.common_tags
}

# User Node Pool (Spot.io Managed)
resource "azurerm_kubernetes_cluster_node_pool" "user_pool" {
  name                  = "user"
  kubernetes_cluster_id = azurerm_kubernetes_cluster.pulse_cluster.id
  vm_size              = var.user_vm_size
  node_count           = var.user_node_count
  availability_zones   = var.availability_zones

  # Spot.io Integration Labels
  node_labels = {
    "spotinst.io/node-lifecycle" = "spot"
    "covetrus.com/pool-type"     = "user"
    "covetrus.com/workload"      = "pulse-microservices"
  }

  # Taints for workload isolation
  node_taints = var.user_node_taints

  tags = local.common_tags
}

# Private Endpoint for API Server
resource "azurerm_private_endpoint" "aks_api" {
  name                = "${var.cluster_name}-api-endpoint"
  location           = var.location
  resource_group_name = var.resource_group_name
  subnet_id          = var.private_endpoint_subnet_id

  private_service_connection {
    name                           = "${var.cluster_name}-api-connection"
    private_connection_resource_id = azurerm_kubernetes_cluster.pulse_cluster.id
    subresource_names             = ["management"]
    is_manual_connection          = false
  }

  tags = local.common_tags
}
```

#### **variables.tf - Configuration Parameters**
```hcl
# Cluster Configuration
variable "cluster_name" {
  description = "Name of the AKS cluster"
  type        = string
  validation {
    condition     = can(regex("^k8s-aks-[a-z]+-us-c01-(pr|fa)$", var.cluster_name))
    error_message = "Cluster name must follow pattern: k8s-aks-{env}-us-c01-{pr|fa}"
  }
}

variable "environment" {
  description = "Environment name (dev, qa, int, prod)"
  type        = string
  validation {
    condition     = contains(["dev", "qa", "int", "prod"], var.environment)
    error_message = "Environment must be one of: dev, qa, int, prod"
  }
}

# System Pool Configuration
variable "system_node_count" {
  description = "Number of nodes in system pool"
  type        = number
  default     = 2
  validation {
    condition     = var.system_node_count >= 1 && var.system_node_count <= 5
    error_message = "System node count must be between 1 and 5"
  }
}

variable "system_vm_size" {
  description = "VM size for system nodes"
  type        = string
  default     = "Standard_D2s_v3"
}

# User Pool Configuration  
variable "user_node_count" {
  description = "Initial number of nodes in user pool"
  type        = number
  default     = 3
}

variable "user_vm_size" {
  description = "VM size for user nodes"
  type        = string
  default     = "Standard_D4s_v3"
}

variable "user_node_taints" {
  description = "Taints for user node pool"
  type        = list(string)
  default     = ["covetrus.com/user-workloads:NoSchedule"]
}

# Security & Networking
variable "admin_group_object_ids" {
  description = "Azure AD group IDs for cluster admins"
  type        = list(string)
  sensitive   = true
}

variable "private_dns_zone_id" {
  description = "Private DNS zone for cluster"
  type        = string
}

variable "private_endpoint_subnet_id" {
  description = "Subnet for private endpoints"
  type        = string
}
```

#### **Environment-Specific tfvars Examples**

**dev-core.tfvars:**
```hcl
cluster_name                = "k8s-aks-dev-us-c01-pr"
environment                = "dev"
location                   = "Central US"
resource_group_name        = "k8s-rg-dev-us-c01-pr"
dns_prefix                 = "k8s-dev-c01"

# Smaller configuration for dev
system_node_count          = 1
system_vm_size             = "Standard_B2s"
user_node_count           = 2
user_vm_size              = "Standard_D2s_v3"

# Security
admin_group_object_ids     = ["12345678-1234-1234-1234-123456789abc"]
private_dns_zone_id        = "/subscriptions/.../privateDnsZones/dev.privatelink.centralus.azmk8s.io"
private_endpoint_subnet_id = "/subscriptions/.../subnets/dev-private-endpoints"
```

**prod-core.tfvars:**
```hcl
cluster_name                = "k8s-aks-prod-us-c01-pr"
environment                = "prod"
location                   = "Central US"
resource_group_name        = "k8s-rg-prod-us-c01-pr"
dns_prefix                 = "k8s-prod-c01"

# Production-grade configuration
system_node_count          = 3
system_vm_size             = "Standard_D2s_v3"
user_node_count           = 5
user_vm_size              = "Standard_D4s_v3"

# Enhanced security for production
admin_group_object_ids     = ["87654321-4321-4321-4321-cba987654321"]
private_dns_zone_id        = "/subscriptions/.../privateDnsZones/prod.privatelink.centralus.azmk8s.io"
private_endpoint_subnet_id = "/subscriptions/.../subnets/prod-private-endpoints"
```

### **Application Deployment - Separate from Infrastructure**

#### **Real Production Example: Cirrus-ClientPatient-Microservice**

Based on your Dynatrace observations and the actual `Cirrus-ClientPatient-Microservice1` structure:

**What You See in Dynatrace:**
```
Namespace: dev-cirrus-clientpatient

Workloads:
├── dev-clientpatient-api-deployment (Deployment object - creates pods)
├── dev-clientpatient-api-primary (Service/Ingress endpoint)
└── dev-clientpatient-api-svc (ClusterIP Service - internal communication)
```

**Where Your YAML/Deployment Objects Live:**
```
C:\AI-Services\Cirrus-ClientPatient-Microservice1\
├── API\
│   └── ClientPatientAPI\
│       └── .harness\                    # Application deployment config
│           ├── values.yaml              # Helm values (Kubernetes config)
│           ├── service\
│           │   └── clientpatient_api.yaml   # Harness service definition
│           └── overrides\               # Environment-specific overrides
├── .harness\                           # Root-level pipeline orchestration
└── platform-infrastructure\           # ONLY cluster creation (separate repo)
```

**Production YAML Configuration (from values.yaml):**
```yaml
# Real configuration from Cirrus-ClientPatient-Microservice1
pulse:
  componentType: api

# Service Mesh Integration (Advanced networking)
mesh:
  enabled: true
  traffic_permission:
    allowed_services:
      - clientpatient-client-stateconsumer

# Kubernetes Service (ClusterIP for internal communication)
service:
  enabled: true
  # target_port: 8080 (default)

# External Access via Kong Gateway (Enhanced LoadBalancer)
ingress:
  routes:
    primary:
      enabled: true
      path: /pims/clientpatient-api/    # External route path

# Container Configuration
container:
  readiness:
    probe_path: /api/v1/ping          # Health check endpoint

# Environment Variables
env:
  config:
    OutboxSettings__PublisherEnabled: false
    ElasticPoolName: "DeadPool"
    http20Enabled: true
  secrets:
    EvetClient__ApiKey: <+secrets.getValue("dev-eVetACL-ApiKey")>
```

**Why Two Harness Directories?**

**Root `.harness/` (Microservice Level):**
- **Pipeline Orchestration**: Coordinates deployment of multiple components
- **Cross-component Dependencies**: API → BFF → FrontEnd deployment order
- **Infrastructure Integration**: Links to cluster infrastructure
- **Multi-environment Promotion**: DEV → QA → INT → PROD workflows

**API `.harness/` (Component Level):**
- **Component-specific Configuration**: API container settings, health checks
- **Service Definition**: Kubernetes Service, Ingress, ConfigMaps
- **Environment Overrides**: Different settings per environment
- **Artifact Management**: Container image versions and registries

```
Deployment Hierarchy:
┌─────────────────────────────────────────────────────────────────┐
│ Root .harness/ (Microservice Orchestration)                     │
│  ├── Coordinates API + BFF + FrontEnd deployment               │
│  ├── Manages environment promotion                             │
│  └── Handles cross-service dependencies                        │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│ API/.harness/ (Component Configuration)                         │
│  ├── Kubernetes Service: ClusterIP for internal communication  │
│  ├── Kong Ingress: /pims/clientpatient-api/ for external access│
│  ├── Service Mesh: Traffic permissions and security            │
│  └── Container: Health checks, environment variables           │
└─────────────────────────────────────────────────────────────────┘
```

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

**From Our Study vs Production Reality:**
```yaml
# What we learned (basic pattern):
LoadBalancer: "Direct external access"
ClusterIP: "Internal cluster communication"

# What you see in production (enterprise pattern):
Kong Gateway: "Enhanced LoadBalancer + Authentication + Routing + Rate Limiting"
ClusterIP: "Standard Kubernetes ClusterIP (exactly what we studied)"
Service Mesh: "Advanced internal communication with security policies"
```

**This is exactly the pattern we studied, but with enterprise enhancements!**

#### **Application Deployment Methods - Study vs Production Reality:**

**🎯 Key Question: Is Harness Template Different Than YAML?**

**Answer: Harness USES Kubernetes YAML, but adds enterprise management on top!**

### **🔍 What Are These Deployment Methods Exactly?**

Before diving into specific examples, let's understand what each approach actually is:

#### **📋 Quick Definitions:**

**kubectl apply:** Direct command-line tool that applies raw Kubernetes YAML files to clusters
**Helm Charts:** Package manager for Kubernetes with templating capabilities (like npm for Node.js or pip for Python)
**GitOps:** Methodology where infrastructure and applications are managed through Git repositories
**Harness:** Enterprise CI/CD platform that orchestrates deployments with advanced features

#### **🏢 What Pulse Production Actually Uses:**

```
┌─────────────────────────────────────────────────────────────────┐
│                   Pulse Production Reality                      │
├─────────────────────────────────────────────────────────────────┤
│ ✅ PRIMARY: Harness          - All production deployments      │
│ ✅ SECONDARY: kubectl apply  - Emergency/debugging only        │
│ ❌ NOT USED: Helm Charts     - Replaced by Harness templates   │
│ ❌ NOT USED: ArgoCD/GitOps   - Harness provides GitOps features│
└─────────────────────────────────────────────────────────────────┘
```

**Why This Choice?**
- **Harness:** Provides enterprise features (approvals, rollbacks, security) that Helm lacks
- **kubectl:** Kept for emergency access and debugging scenarios
- **No Helm:** Harness templates provide same functionality with better enterprise integration
- **No ArgoCD:** Harness includes GitOps capabilities built-in

#### **🧩 Understanding the Components:**

**1. Helm-Style Templating (Used by Both Helm & Harness):**
```yaml
# Template Syntax (same in both Helm and Harness):
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ .Values.service.name }}          # Variable substitution
spec:
  replicas: {{ .Values.container.replicas }} # Dynamic values
  template:
    spec:
      containers:
      - image: {{ .Values.image.repository }}:{{ .Values.image.tag }}
        {{- if .Values.service.enabled }}    # Conditional logic
        ports:
        - containerPort: {{ .Values.service.port }}
        {{- end }}
```

**2. GitOps Philosophy (Implemented in Harness):**
```
Git Repository (Source of Truth)
        ↓
Automated Pipeline (Harness monitors Git)
        ↓
Cluster Deployment (Automatic sync)
        ↓
Desired State Maintained (Auto-healing)
```

**3. Enterprise CI/CD (What Harness Adds):**
```
┌─────────────────────────────────────────────────────────────────┐
│ Code Commit → Build → Test → Security Scan → Approval → Deploy │
│                                    ↑                           │
│              Enterprise Features: Approvals, RBAC, Audit       │
└─────────────────────────────────────────────────────────────────┘
```

### **📊 Comparison Matrix:**

```
 Evolution of Deployment Approaches:
┌─────────────────┬─────────────────┬─────────────────┬─────────────────┬──────────────────┐
│ Method          │ YAML Type       │ Management      │ Used In         │ Pulse Uses       │
├─────────────────┼─────────────────┼─────────────────┼─────────────────┼──────────────────┤
│ kubectl apply   │ Raw K8s YAML    │ Manual          │ Learning/Testing│ ✅ Emergency Only│
│ Helm Charts     │ Templated YAML  │ Semi-automated  │ Mid-size teams  │ ❌ Replaced      │
│ GitOps (ArgoCD) │ Declarative     │ Automated       │ Large teams     │ ❌ Built into    │
│                 │                 │                 │                 │   Harness        │
│ Harness         │ Templated YAML  │ Enterprise CI/CD│ Production      │ ✅ Primary       │
└─────────────────┴─────────────────┴─────────────────┴─────────────────┴──────────────────┘
```

### **🔄 How They All Connect:**

```
All Methods Use the Same Foundation:
┌─────────────────────────────────────────────────────────────────┐
│                    Kubernetes YAML                             │
│  ├── Deployments (Pods, Containers, Images)                   │
│  ├── Services (Networking, Load balancing)                    │
│  ├── ConfigMaps (Configuration data)                          │
│  └── Secrets (Sensitive data)                                 │
└─────────────────────────────────────────────────────────────────┘
                              ↑
                    All methods create these
                    
Different Management Layers:
┌─────────────────┬─────────────────┬─────────────────┬─────────────────┐
│ kubectl         │ Helm            │ ArgoCD          │ Harness         │
│ (Raw files)     │ (Templates)     │ (Git sync)      │ (Enterprise)    │
│                 │                 │                 │                 │
│ Manual apply    │ Package mgmt    │ Auto sync       │ Full pipeline   │
│ No templating   │ Value subst     │ Git-based       │ Approval gates  │
│ No rollback     │ Simple rollback │ Config drift    │ Advanced deploy │
│ No approval     │ Limited approval│ Limited enterprise│ Enterprise RBAC│
└─────────────────┴─────────────────┴─────────────────┴─────────────────┘
                              ↓
                    Same Kubernetes API Server
                              ↓
                    Same Pods, Services, etc.
```

**1. Direct kubectl Apply (What We Studied):**
```bash
# Manual deployment - good for learning, bad for production
# Files you would create manually:
C:\AI-Services\Cirrus-ClientPatient-Microservice1\API\deploy\deployment.yaml
C:\AI-Services\Cirrus-ClientPatient-Microservice1\API\deploy\service.yaml
C:\AI-Services\Cirrus-ClientPatient-Microservice1\API\deploy\configmap.yaml

# Deploy command:
kubectl apply -f C:\AI-Services\Cirrus-ClientPatient-Microservice1\API\deploy\

# What this creates (same as what you see in Dynatrace):
# → dev-clientpatient-api-deployment (Deployment)
# → dev-clientpatient-api-svc (Service)
# → dev-clientpatient-api-configmap (ConfigMap)

# Problems with this approach:
# ❌ No environment management (same YAML for dev/prod)
# ❌ No rollback capability
# ❌ No approval workflows
# ❌ No deployment history
# ❌ Manual secret management
```

**2. Helm Charts (Templated YAML):**
```bash
# Template-based deployment - better for multiple environments
# File structure (if we used Helm instead of Harness):
C:\AI-Services\Cirrus-ClientPatient-Microservice1\charts\clientpatient-api\
├── Chart.yaml              # Helm chart metadata
├── values.yaml            # Default configuration values
├── values-dev.yaml        # DEV environment values
├── values-prod.yaml       # PROD environment values
└── templates\             # Kubernetes YAML templates
    ├── deployment.yaml    # {{ .Values.image.tag }} templating
    ├── service.yaml       # {{ .Values.service.port }} templating
    └── ingress.yaml       # {{ .Values.ingress.path }} templating

# Deploy commands:
helm install clientpatient-api ./charts/clientpatient-api \
  --namespace dev-cirrus-clientpatient \
  --values ./charts/clientpatient-api/values-dev.yaml \
  --set image.tag=latest \
  --set ingress.path=/pims/clientpatient-api/

# What this creates (same as what you see in Dynatrace):
# → dev-clientpatient-api-deployment (Deployment)
# → dev-clientpatient-api-svc (ClusterIP Service)
# → dev-clientpatient-api-primary (Kong Ingress)

# Benefits over raw YAML:
# ✅ Template reuse across environments
# ✅ Value substitution (dev vs prod settings)
# ✅ Version management
# ✅ Rollback support
# ❌ Still manual deployment process
# ❌ Limited approval workflows
```

**3. GitOps with ArgoCD (Declarative Automation):**
```yaml
# File location: C:\AI-Services\argocd-configs\clientpatient-app.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: clientpatient-api
  namespace: argocd
spec:
  project: pulse-microservices
  source:
    repoURL: https://github.com/Pulse/Cirrus-ClientPatient-Microservice1
    path: API/deploy                    # Points to Kubernetes YAML files
    targetRevision: HEAD
  destination:
    server: https://k8s-aks-dev-us-c01-pr-f44fv32n.84c916f8.privatelink.centralus.azmk8s.io
    namespace: dev-cirrus-clientpatient
  syncPolicy:
    automated:
      prune: true                       # Remove deleted resources
      selfHeal: true                   # Auto-fix configuration drift

# What this creates (same as what you see in Dynatrace):
# → dev-clientpatient-api-deployment (from deployment.yaml)
# → dev-clientpatient-api-svc (from service.yaml)
# → dev-clientpatient-api-primary (from ingress.yaml)

# Benefits:
# ✅ Git-based deployment (GitOps pattern)
# ✅ Automatic synchronization
# ✅ Configuration drift detection
# ✅ Declarative desired state
# ❌ Complex initial setup
# ❌ Limited enterprise features (approvals, etc.)
```

**4. Harness (Production Enterprise Pattern - What You're Using):**
```yaml
# Harness combines the best of all approaches:

# File: C:\AI-Services\Cirrus-ClientPatient-Microservice1\API\ClientPatientAPI\.harness\service\clientpatient_api.yaml
service:
  name: clientpatient-api
  serviceDefinition:
    type: Kubernetes                   # Uses Kubernetes YAML underneath!
    spec:
      manifests:                       # Points to Kubernetes templates
        - manifest:
            identifier: Deployment
            type: K8sManifest
            spec:
              store:
                type: Github
                spec:
                  gitFetchType: Branch
                  paths:
                    - API/deploy/       # Same as ArgoCD - points to K8s YAML!
      artifacts:
        primary:
          type: DockerRegistry          # Container image management
          spec:
            connectorRef: shared_acr    # Enterprise registry integration

# File: C:\AI-Services\Cirrus-ClientPatient-Microservice1\API\ClientPatientAPI\.harness\values.yaml
pulse:
  componentType: api                   # Harness-specific metadata
  
# This becomes standard Kubernetes YAML:
service:
  enabled: true                        # → Creates ClusterIP Service
  target_port: 8080                   # → Service spec.ports.targetPort
  
ingress:
  routes:
    primary:
      enabled: true                    # → Creates Kong Ingress
      path: /pims/clientpatient-api/   # → Ingress spec.rules.paths

container:
  readiness:
    probe_path: /api/v1/ping          # → Deployment readinessProbe
    
env:
  config:
    OutboxSettings__PublisherEnabled: false  # → Deployment env variables
    ElasticPoolName: "DeadPool"
  secrets:
    EvetClient__ApiKey: <+secrets.getValue("dev-eVetACL-ApiKey")>  # → Secret management

# Benefits of Harness approach:
# ✅ Uses standard Kubernetes YAML (no vendor lock-in)
# ✅ Enterprise CI/CD pipeline integration
# ✅ Approval workflows and gates
# ✅ Advanced deployment strategies (blue/green, canary)
# ✅ Rollback and deployment history
# ✅ Secret management integration
# ✅ Multi-environment promotion (dev → qa → prod)
# ✅ RBAC and audit logging
```

**🔄 How Harness Templates Work:**
```
1. Your values.yaml (Configuration)
   ↓
2. Harness Templates (Uses Helm-style templating)
   ↓  
3. Generated Kubernetes YAML (Standard K8s objects)
   ↓
4. kubectl apply (Same as method #1, but automated)
   ↓
5. Kubernetes API Server (Creates pods, services, etc.)
```

**Example Transformation:**
```yaml
# Input: values.yaml
service:
  enabled: true
  target_port: 8080
  
# Harness Template Processing:
{{#if service.enabled}}
apiVersion: v1
kind: Service
metadata:
  name: {{ .Values.service.name }}
spec:
  ports:
  - port: {{ .Values.service.target_port }}
{{/if}}

# Output: Standard Kubernetes YAML
apiVersion: v1
kind: Service
metadata:
  name: clientpatient-api
spec:
  ports:
  - port: 8080
    targetPort: 8080
  selector:
    app: clientpatient-api
```

#### **Why This Separation?**

**Infrastructure (Terraform):**
- **Runs once** per environment
- **Long-lived** resources
- **Platform team** responsibility
- **Cluster-wide** configuration

**Applications (YAML/Helm):**
- **Runs frequently** (every deployment)
- **Short-lived** updates
- **Development team** responsibility
- **Service-specific** configuration

### **Connection to Your Workspace:**

Each microservice in your workspace (`C:\AI-Services\`) has its own deployment manifests:
- **API/deploy/**: Kubernetes YAML files
- **BFF/deploy/**: Backend-for-Frontend deployment
- **FrontEnd/deploy/**: Angular application deployment

**Terraform just creates the playground; your microservice YAML files create the actual game!**

#### **From Study Examples to Real Production - YAML Evolution**

**Remember our e-commerce example from studying?**
```yaml
# What we studied (Raw Kubernetes YAML):
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-backend
spec:
  replicas: 3
  selector:
    matchLabels:
      app: api-backend
  template:
    metadata:
      labels:
        app: api-backend
    spec:
      containers:
      - name: api
        image: myregistry.azurecr.io/ecommerce-api:v1.2.0
        ports:
        - containerPort: 8080
        env:
        - name: DB_HOST
          value: mysql
---
apiVersion: v1
kind: Service
metadata:
  name: api-service
spec:
  selector:
    app: api-backend
  ports:
  - port: 8080
    targetPort: 8080
```

**What you see in production (Harness Templates + Values):**

**🔄 Evolution: Raw YAML → Harness Templates → Values Files**

**1. Raw Kubernetes YAML (What we studied):**
```yaml
# Direct YAML - hardcoded values, manual management
apiVersion: apps/v1
kind: Deployment
metadata:
  name: medical-record-api        # Hardcoded name
spec:
  replicas: 3                     # Hardcoded replica count
  containers:
  - image: myregistry.azurecr.io/api:v1.2.0  # Hardcoded image
    env:
    - name: DB_HOST
      value: mysql                # Hardcoded database host
```

**2. Harness Templates (Enterprise Pattern):**
```yaml
# Template with variables - reusable across environments
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ .Values.service.name }}-{{ .Values.environment }}
spec:
  replicas: {{ .Values.container.replicas }}
  containers:
  - image: {{ .Values.image.repository }}:{{ .Values.image.tag }}
    env:
    - name: DB_HOST
      value: {{ .Values.database.host }}
```

**3. Values Files (Configuration Separation):**
```yaml
# values.yaml - Configuration separated from templates
service:
  name: clientpatient-api
  enabled: true

container:
  replicas: 3
  readiness:
    probe_path: /api/v1/ping

image:
  repository: sharedacrprodusc01.azurecr.io/pulse/cirrus-clientpatient-microservice/api
  tag: latest

database:
  host: clientpatient-db-service

ingress:
  routes:
    primary:
      enabled: true
      path: /pims/clientpatient-api/
```

### **Breaking Down Cirrus-ClientPatient-Microservice Files:**

**File Structure in `.harness/` (Exact Locations):**
```
C:\AI-Services\Cirrus-ClientPatient-Microservice1\API\ClientPatientAPI\.harness\
├── values.yaml                 # 🎛️ Configuration (like our raw YAML values)
├── service\
│   └── clientpatient_api.yaml  # 📋 Harness service definition
├── overrides\                  # 🔧 Environment-specific tweaks
│   ├── dev\                    # DEV environment overrides
│   ├── qa\                     # QA environment overrides
│   ├── int\                    # INT environment overrides
│   └── prod\                   # PROD environment overrides
├── common.tfvars              # 🏗️ Infrastructure variables
└── README.md                   # 📖 Documentation
```

**📂 Complete Production File Mapping:**
```
📁 Production Files (What DevOps Team Uses):
├── C:\AI-Services\Cirrus-ClientPatient-Microservice1\API\ClientPatientAPI\.harness\values.yaml
│   └── Contains: service config, container settings, ingress routes
│
├── C:\AI-Services\Cirrus-ClientPatient-Microservice1\API\ClientPatientAPI\.harness\service\clientpatient_api.yaml
│   └── Contains: Harness service definition, artifact sources, deployment config
│
├── C:\AI-Services\Cirrus-ClientPatient-Microservice1\API\ClientPatientAPI\.harness\overrides\dev\values.yaml
│   └── Contains: DEV-specific overrides (smaller replicas, dev endpoints)
│
├── C:\AI-Services\Cirrus-ClientPatient-Microservice1\API\ClientPatientAPI\.harness\overrides\prod\values.yaml
│   └── Contains: PROD-specific overrides (higher replicas, prod endpoints)
│
└── C:\AI-Services\Cirrus-ClientPatient-Microservice1\.harness\*
    └── Contains: Root pipeline orchestration, cross-component dependencies
```

#### **1. values.yaml - The Heart of Configuration**
**Purpose:** Replaces all the hardcoded values from our study examples

```yaml
# From Our Study Example:
# env:
# - name: DB_HOST
#   value: mysql                    # Hardcoded!

# Production Pattern in values.yaml:
env:
  config:
    OutboxSettings__PublisherEnabled: false  # Configurable!
    ElasticPoolName: "DeadPool"             # Environment-specific!
    http20Enabled: true                     # Feature flags!
  secrets:                                  # Secure secret management
    EvetClient__ApiKey: <+secrets.getValue("dev-eVetACL-ApiKey")>

# From Our Study Example:
# replicas: 3                      # Hardcoded!

# Production Pattern:
container:
  # replicas: 2                    # Configurable per environment
  readiness:
    probe_path: /api/v1/ping       # Health check endpoint

# From Our Study Example:
# ports:
# - port: 8080                     # Hardcoded!

# Production Pattern:  
service:
  enabled: true                    # Can disable for testing
  # target_port: 8080             # Configurable

# From Our Study Example:
# type: LoadBalancer               # Static exposure

# Production Pattern:
ingress:
  routes:
    primary:
      enabled: true                # Can enable/disable external access
      path: /pims/clientpatient-api/  # Configurable path
```

#### **2. service/clientpatient_api.yaml - Harness Service Definition**
**Purpose:** Tells Harness HOW to deploy (like our Deployment YAML structure)

```yaml
service:
  name: clientpatient-api          # Service identifier in Harness
  identifier: clientpatientapi     # Unique ID for pipelines
  orgIdentifier: Pulse             # Organization in Harness
  projectIdentifier: cirrusclientpatient  # Project grouping
  serviceDefinition:
    spec:
      artifacts:                   # Where to get container images
        primary:
          sources:
            - spec:
                registry: sharedacrprodusc01               # Azure Container Registry
                repository: covetrus/cirrus-clientpatient-microservice/api  # Image path
                tag: <+input>        # Tag selected at deployment time
              identifier: az_acr
              type: Acr             # Azure Container Registry type
```

#### **3. Comparison: Study vs Production**

**Our E-commerce Study Example:**
```yaml
# Single YAML file with everything hardcoded
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-backend              # Fixed name
spec:
  replicas: 3                    # Fixed replicas
  template:
    spec:
      containers:
      - name: api
        image: myregistry.azurecr.io/ecommerce-api:v1.2.0  # Fixed image
        env:
        - name: DB_HOST
          value: mysql           # Fixed database
---
apiVersion: v1
kind: Service
metadata:
  name: api-service              # Fixed service name
spec:
  ports:
  - port: 8080                   # Fixed port
```

**Production ClientPatient Pattern:**
```yaml
# values.yaml (Configuration Layer)
pulse:
  componentType: api             # Service type

service:
  enabled: true                  # Configurable enable/disable

container:
  readiness:
    probe_path: /api/v1/ping     # Configurable health check

ingress:
  routes:
    primary:
      enabled: true              # Configurable external access
      path: /pims/clientpatient-api/  # Configurable path

env:
  config:                        # Configurable environment variables
    OutboxSettings__PublisherEnabled: false
    ElasticPoolName: "DeadPool"
```

#### **4. Why This Evolution?**

**Problems with Raw YAML (Our Study Approach):**
- ❌ **Hardcoded values**: Can't reuse across environments
- ❌ **Manual management**: Error-prone deployments
- ❌ **No secrets management**: Passwords in plain text
- ❌ **No version control**: Difficult to track changes

**Benefits of Harness Pattern (Production Approach):**
- ✅ **Environment flexibility**: Same template, different values
- ✅ **Automated deployments**: Pipeline-driven releases
- ✅ **Secret management**: Secure credential handling
- ✅ **Rollback capability**: Easy to revert bad deployments
- ✅ **Audit trail**: Who deployed what, when

#### **5. Putting It All Together**

**Your Dynatrace Observations Make Sense Now:**
```
Study Example Result:
└── api-backend (Deployment)
    └── api-service (Service)

Production Result:
└── dev-clientpatient-api-deployment (Deployment from values.yaml)
    ├── dev-clientpatient-api-svc (ClusterIP Service from service.enabled: true)
    └── dev-clientpatient-api-primary (Kong Ingress from ingress.routes.primary)
```

**The Harness files are essentially the "production-ready" version of our study YAML examples, with enterprise features like:**
- Configuration management
- Multi-environment support
- Secret management
- Automated deployments
- Rollback capabilities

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
Kong Gateway (External): "LoadBalancer + Authentication + Routing"
ClusterIP Service (Internal): "Standard Kubernetes service (what we studied)"
Service Mesh (Advanced): "Enhanced internal communication with policies"
```

### **🔍 How to Identify Service Types from Harness Templates**

**Question: How do you know from the template files what type of service gets created?**

**Answer: Look at the Harness `values.yaml` configuration!**

#### **1. Identifying ClusterIP Service (Standard Kubernetes)**

**File to check:** `C:\AI-Services\Cirrus-ClientPatient-Microservice1\API\ClientPatientAPI\.harness\values.yaml`

```yaml
# ClusterIP Service Configuration:
service:
  enabled: true                    # ← This creates ClusterIP Service
  # target_port: 8080             # ← Port for internal communication
  # type: ClusterIP               # ← Default type (usually omitted)
```

**What this creates in Production:**
- Object: `dev-clientpatient-api-svc`
- Type: ClusterIP Service
- Purpose: Internal pod-to-pod communication
- Access: `http://dev-clientpatient-api-svc:8080` (from within cluster)

#### **2. Identifying Kong Gateway (Enhanced LoadBalancer)**

**File to check:** Same `values.yaml` file

```yaml
# Kong Gateway Configuration:
ingress:
  routes:
    primary:
      enabled: true                # ← This creates Kong Gateway route
      path: /pims/clientpatient-api/  # ← External path
      # Automatically creates LoadBalancer-style access
```

**What this creates in Production:**
- Object: `dev-clientpatient-api-primary`
- Type: Kong Gateway route (enhanced LoadBalancer)
- Purpose: External internet access
- Access: `https://gateway-dev.cvetgss.io/pims/clientpatient-api/`

#### **3. Decision Matrix from Template Files**

```
Configuration Check:
┌─────────────────────┬─────────────────────┬─────────────────────┐
│ Template Setting    │ Creates             │ Purpose             │
├─────────────────────┼─────────────────────┼─────────────────────┤
│ service:            │ ClusterIP Service   │ Internal access     │
│   enabled: true     │ (dev-*-api-svc)     │ Pod → Pod           │
├─────────────────────┼─────────────────────┼─────────────────────┤
│ ingress:            │ Kong Gateway        │ External access     │
│   routes:           │ (dev-*-api-primary) │ Internet → Pod      │
│     primary:        │                     │                     │
│       enabled: true │                     │                     │
├─────────────────────┼─────────────────────┼─────────────────────┤
│ Both enabled        │ Both created!       │ Dual access paths  │
│ (Production pattern)│ ClusterIP + Kong    │ Internal + External │
└─────────────────────┴─────────────────────┴─────────────────────┘
```

#### **4. Real-World kubectl Commands to Verify**

**Check ClusterIP Service:**
```bash
kubectl get service dev-clientpatient-api-svc -n dev-cirrus-clientpatient
# Output shows:
# TYPE: ClusterIP
# CLUSTER-IP: 10.xxx.xxx.xxx (internal only)
# EXTERNAL-IP: <none>
```

**Check Kong Gateway:**
```bash
kubectl get ingress -n dev-cirrus-clientpatient
# Or check Kong-specific resources:
kubectl get kongingress -n dev-cirrus-clientpatient
```

#### **5. From Harness Service Definition File**

**File to check:** `C:\AI-Services\Cirrus-ClientPatient-Microservice1\API\ClientPatientAPI\.harness\service\clientpatient_api.yaml`

```yaml
# This file tells Harness WHAT to deploy:
service:
  serviceDefinition:
    type: Kubernetes               # ← Uses Kubernetes manifests
    spec:
      manifests:                   # ← Points to K8s templates that interpret values.yaml
        - manifest:
            identifier: Service    # ← Will create Service based on values.yaml
            type: K8sManifest
        - manifest:
            identifier: Ingress    # ← Will create Ingress based on values.yaml  
            type: K8sManifest
```

#### **6. Template Processing Flow**

```
values.yaml Configuration:
  ↓
Harness Template Engine (similar to Helm):
  ↓
Generated Kubernetes YAML:

# From service.enabled: true
apiVersion: v1
kind: Service
metadata:
  name: dev-clientpatient-api-svc
spec:
  type: ClusterIP                  # ← Standard Kubernetes ClusterIP
  ports:
  - port: 8080
  selector:
    app: clientpatient-api

---
# From ingress.routes.primary.enabled: true  
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: dev-clientpatient-api-primary
  annotations:
    konghq.com/plugins: "rate-limiting, auth"  # ← Kong-specific annotations
spec:
  rules:
  - host: gateway-dev.cvetgss.io
    http:
      paths:
      - path: /pims/clientpatient-api/
        backend:
          service:
            name: dev-clientpatient-api-svc   # ← Points to ClusterIP Service!
            port:
              number: 8080
```

#### **7. Quick Identification Guide**

**To quickly identify what gets created, check these files:**

```bash
# 1. Check values.yaml for configuration:
cat C:\AI-Services\Cirrus-ClientPatient-Microservice1\API\ClientPatientAPI\.harness\values.yaml

# Look for:
service:
  enabled: true     # ← ClusterIP will be created

ingress:
  routes:
    primary:
      enabled: true  # ← Kong Gateway will be created

# 2. Check environment overrides for differences:
cat C:\AI-Services\Cirrus-ClientPatient-Microservice1\API\ClientPatientAPI\.harness\overrides\prod\values.yaml

# Production might have:
service:
  enabled: true
  replicas: 5       # ← More replicas than DEV

ingress:
  routes:
    primary:
      enabled: true
      rate_limit: 1000  # ← Different limits per environment
```

**Summary: Both services exist because BOTH `service.enabled: true` AND `ingress.routes.primary.enabled: true` are set in the values.yaml - this is the production pattern for dual access (internal + external)!**

### **🧪 Testing Kong Gateway Endpoints with Postman**

#### **🏗️ How Gateway URLs Are Constructed - Step by Step**

Let me explain exactly how we derive the gateway URLs using your ClientPatient API as an example:

**1. DNS Infrastructure Setup:**
```
Cluster: k8s-aks-dev-us-c01-pr
CNAME Record: k8s-aks-dev-us-c01-pr.cvetgss.io  
CNAME Value: k8s-ingress-ip-dev-us-c01-pr.centralus.cloudapp.azure.com

What this means:
├── k8s-aks-dev-us-c01-pr.cvetgss.io (friendly domain name)
│   ↓ resolves to
└── k8s-ingress-ip-dev-us-c01-pr.centralus.cloudapp.azure.com (actual Azure Load Balancer)
```

**2. Kong Gateway Deployment:**
```
Cluster: k8s-aks-dev-us-c01-pr
Gateway Type: External  
Product Type: Enterprise
Namespace: dev-kong-ent
IngressClass: kong-ent-azure

What this creates:
├── External Gateway (internet-accessible)
├── Kong Enterprise features (advanced routing, auth, plugins)
├── Deployed in dev-kong-ent namespace
└── Uses kong-ent-azure ingress class for routing
```

**3. Gateway Domain Mapping:**
```
Pattern: gateway-{environment}.cvetgss.io
├── DEV: gateway-dev.cvetgss.io
├── QA: gateway-qa.cvetgss.io  
├── INT: gateway-int.cvetgss.io
└── PROD: gateway-prod.cvetgss.io

Behind the scenes:
gateway-dev.cvetgss.io → k8s-aks-dev-us-c01-pr.cvetgss.io → Azure Load Balancer
```

#### **🌐 Complete URL Construction Process**

**Step 1: Base Gateway Domain**
```
Environment: DEV
Base Domain: gateway-dev.cvetgss.io
```

**Step 2: Add Ingress Path (from your values.yaml)**
```yaml
ingress:
  routes:
    primary:
      enabled: true
      path: /pims/clientpatient-api/
```
**Result:** `gateway-dev.cvetgss.io/pims/clientpatient-api/`

**Step 3: Add API Endpoints (from your application)**
```
Health Check: /api/v1/ping
Clients: /api/v1/clients
```
**Final URLs:**
- `https://gateway-dev.cvetgss.io/pims/clientpatient-api/api/v1/ping`
- `https://gateway-dev.cvetgss.io/pims/clientpatient-api/api/v1/clients`

#### **🔄 Traffic Flow Analysis**

```
Complete Request Flow:
┌─────────────────────────────────────────────────────────────────────┐
│ 1. Browser/Postman Request                                         │
│    https://gateway-dev.cvetgss.io/pims/clientpatient-api/api/v1/ping│
└─────────────────────────────────────────────────────────────────────┘
                                    ↓
┌─────────────────────────────────────────────────────────────────────┐
│ 2. DNS Resolution                                                   │
│    gateway-dev.cvetgss.io → k8s-aks-dev-us-c01-pr.cvetgss.io      │
│                            → k8s-ingress-ip-dev-us-c01-pr...       │
└─────────────────────────────────────────────────────────────────────┘
                                    ↓
┌─────────────────────────────────────────────────────────────────────┐
│ 3. Azure Load Balancer                                             │
│    Routes to Kong Gateway pods in dev-kong-ent namespace           │
└─────────────────────────────────────────────────────────────────────┘
                                    ↓
┌─────────────────────────────────────────────────────────────────────┐
│ 4. Kong Gateway (Enterprise)                                       │
│    - Matches path: /pims/clientpatient-api/                        │
│    - Applies auth, rate limiting, etc.                             │
│    - Routes to ClientPatient API service                           │
└─────────────────────────────────────────────────────────────────────┘
                                    ↓
┌─────────────────────────────────────────────────────────────────────┐
│ 5. ClientPatient API Pod                                           │
│    - Receives: /api/v1/ping (path stripped by Kong)                │
│    - Returns response                                               │
└─────────────────────────────────────────────────────────────────────┘
```

#### **🚨 Why I Identified gateway-dev.cvetgss.io**

**Evidence from your example:**
```
You provided: https://gateway-dev.cvetgss.io/pims/identity-portal/api/v1.0/User/getUserProfileDetails/...

Pattern Analysis:
├── Base: gateway-dev.cvetgss.io (external gateway)
├── Service Path: /pims/identity-portal/  
├── API Path: /api/v1.0/User/getUserProfileDetails/
└── Parameter: yogeshpagarein@gmail.com

Applied to ClientPatient:
├── Base: gateway-dev.cvetgss.io (same external gateway)
├── Service Path: /pims/clientpatient-api/ (from your ingress config)
├── API Path: /api/v1/ping (standard .NET health check)
└── Result: https://gateway-dev.cvetgss.io/pims/clientpatient-api/api/v1/ping
```

#### **🔍 Alternative Gateway Types**

Based on your DNS records, there are multiple gateway access methods:

**1. External Gateway (Public Internet)**
```
URL: https://gateway-dev.cvetgss.io/pims/clientpatient-api/api/v1/ping
Access: No VPN required
Use Case: External API consumers, public endpoints
```

**2. Internal Gateway (VPN Required)**
```  
URL: https://k8s-gateway-oss-internal-dev-us-c01.cvetgss.io/pims/clientpatient-api/api/v1/ping
Host Entry: 10.62.0.8    k8s-gateway-oss-internal-dev-us-c01.cvetgss.io
Access: VPN + hosts file required
Use Case: Internal development, debugging
```

**3. Direct Cluster Access (VPN Required)**
```
URL: https://k8s-aks-dev-us-c01-pr.cvetgss.io/pims/clientpatient-api/api/v1/ping  
Host Entry: Not needed (proper DNS)
Access: VPN required
Use Case: Direct cluster debugging
```

#### **🧪 Postman Testing Configuration**

**Recommended Setup (External Gateway):**
```
Method: GET
URL: https://gateway-dev.cvetgss.io/pims/clientpatient-api/api/v1/ping

Headers:
├── Authorization: Bearer <your-jwt-token>
├── Content-Type: application/json
└── Accept: application/json

Environment Variables (create in Postman):
├── gateway_base_url: https://gateway-dev.cvetgss.io
├── clientpatient_path: /pims/clientpatient-api
├── api_version: /api/v1
└── Complete URL: {{gateway_base_url}}{{clientpatient_path}}{{api_version}}/ping
```

**Alternative Setup (Internal Gateway):**
```
Method: GET  
URL: https://k8s-gateway-oss-internal-dev-us-c01.cvetgss.io/pims/clientpatient-api/api/v1/ping

Prerequisites:
1. Connect to GlobalProtect VPN
2. Add to hosts file: 10.62.0.8    k8s-gateway-oss-internal-dev-us-c01.cvetgss.io

Use Case: When external gateway is not accessible
```

#### **🔧 Testing Commands for Validation**

**Quick Connectivity Tests:**
```bash
# Test external gateway (should work from anywhere)
curl -k https://gateway-dev.cvetgss.io/pims/clientpatient-api/api/v1/ping

# Test internal gateway (VPN + hosts file required)  
curl -k https://k8s-gateway-oss-internal-dev-us-c01.cvetgss.io/pims/clientpatient-api/api/v1/ping

# Test direct cluster access (VPN required)
curl -k https://k8s-aks-dev-us-c01-pr.cvetgss.io/pims/clientpatient-api/api/v1/ping
```

**DNS Resolution Verification:**
```bash
# Verify external gateway DNS
nslookup gateway-dev.cvetgss.io

# Verify cluster DNS (should resolve to Azure Load Balancer)
nslookup k8s-aks-dev-us-c01-pr.cvetgss.io

# Should return: k8s-ingress-ip-dev-us-c01-pr.centralus.cloudapp.azure.com
```

This architecture provides **multiple access paths** to the same service, each optimized for different use cases!

**Question: Can you call `dev-clientpatient-api-primary` from Postman?**

**Answer: Yes! But you use the Kong Gateway URL, not the Kubernetes object name directly.**

#### **1. Understanding the External Access Path**

**What you see in Dynatrace:**
- Object: `dev-clientpatient-api-primary`
- Type: Kong Gateway route
- Purpose: External access configuration

**What you use in Postman:**
- URL: `https://api.dev.core.covetrus.com/pims/clientpatient-api/`
- This is the external endpoint that Kong Gateway exposes

#### **2. Request Flow Diagram**

```
Postman Request:
POST https://api.dev.core.covetrus.com/pims/clientpatient-api/api/v1/clients
    ↓
Kong Gateway (api.dev.core.covetrus.com):
    ↓ (Routes based on path /pims/clientpatient-api/)
dev-clientpatient-api-primary (Kong Route Object):
    ↓ (Forwards to ClusterIP Service)
dev-clientpatient-api-svc (ClusterIP Service):
    ↓ (Load balances to pods)
ClientPatient API Pods (Your C# application)
```

#### **3. Postman Configuration Examples**

**Base URL Setup:**
```
Environment Variable: {{baseUrl}}
Value: https://api.dev.core.covetrus.com/pims/clientpatient-api
```

**Common API Endpoints:**
```bash
# Health Check (Test Kong routing)
GET {{baseUrl}}/api/v1/ping

# Client Operations
GET    {{baseUrl}}/api/v1/clients
POST   {{baseUrl}}/api/v1/clients
PUT    {{baseUrl}}/api/v1/clients/{id}
DELETE {{baseUrl}}/api/v1/clients/{id}

# Patient Operations  
GET    {{baseUrl}}/api/v1/patients
POST   {{baseUrl}}/api/v1/patients
```

#### **4. Authentication Setup**

**Required Headers (Enterprise Kong Setup):**
```json
{
  "Authorization": "Bearer <your-jwt-token>",
  "Content-Type": "application/json",
  "x-api-key": "<api-key-if-required>",
  "x-correlation-id": "{{$guid}}"
}
```

**Token Types You Might Need:**
- **Bearer Token**: JWT for user authentication
- **M2M Token**: Machine-to-machine for service calls
- **API Key**: Kong-specific authentication (if enabled)

#### **5. Testing Strategy**

**Step 1: Test Kong Routing (No Auth)**
```
GET https://api.dev.core.covetrus.com/pims/clientpatient-api/api/v1/ping

Expected Results:
✅ 401 Unauthorized = Kong routing works, needs auth
✅ 200 OK = Kong routing works, no auth required
❌ Connection timeout = Kong routing issue
❌ 404 Not Found = Path configuration issue
```

**Step 2: Test Authentication**
```
GET https://api.dev.core.covetrus.com/pims/clientpatient-api/api/v1/clients
Headers: Authorization: Bearer <token>

Expected Results:
✅ 200 OK + data = Full success
✅ 403 Forbidden = Auth works, but insufficient permissions
❌ 401 Unauthorized = Token invalid/expired
```

**Step 3: Test CRUD Operations**
```
POST https://api.dev.core.covetrus.com/pims/clientpatient-api/api/v1/clients
{
  "name": "Test Client",
  "email": "test@example.com"
}

Expected Results:
✅ 201 Created = API working correctly
✅ 400 Bad Request = Validation working
❌ 500 Internal Server Error = Application issue
```

#### **6. Environment-Specific URLs**

**DEV Environment:**
```
Kong Gateway: https://api.dev.core.covetrus.com
ClientPatient API: https://api.dev.core.covetrus.com/pims/clientpatient-api/
```

**QA Environment:**
```
Kong Gateway: https://api.qa.core.covetrus.com  
ClientPatient API: https://api.qa.core.covetrus.com/pims/clientpatient-api/
```

**Production Environment:**
```
Kong Gateway: https://api.prod.core.covetrus.com
ClientPatient API: https://api.prod.core.covetrus.com/pims/clientpatient-api/
```

#### **7. Troubleshooting Common Issues**

**Connection Timeout:**
```bash
# Issue: Kong Gateway not reachable
# Check: VPN connection (if accessing from corporate network)
# Check: DNS resolution for gateway-dev.cvetgss.io
```

**404 Not Found:**
```bash
# Issue: Path /pims/clientpatient-api/ not configured in Kong
# Check: values.yaml ingress.routes.primary.path setting
# Check: Kong Gateway route configuration
```

**401 Unauthorized:**
```bash
# Issue: Authentication required or token invalid
# Common causes and solutions:

# 1. Check token format in Postman
Header: Authorization
Value: Bearer YOUR_TOKEN_HERE
# ❌ Don't include quotes around the token
# ❌ Don't add "Bearer" in the value if using Bearer Type in Postman

# 2. Verify token is valid
# Test with curl first:
curl -H "Authorization: Bearer YOUR_TOKEN" https://gateway-dev.cvetgss.io/pims/clientpatient-api/api/v1/ping

# 3. Check token expiration
# JWT tokens typically expire every hour
# Get fresh token from your auth service

# 4. Verify token permissions
# Ensure token has access to ClientPatient API resources
# Check token claims/scopes

# 5. Test internal gateway (if VPN connected)
curl -H "Authorization: Bearer YOUR_TOKEN" https://k8s-gateway-oss-internal-dev-us-c01.cvetgss.io/pims/clientpatient-api/api/v1/ping

# 6. Debug with verbose output
curl -v -H "Authorization: Bearer YOUR_TOKEN" https://gateway-dev.cvetgss.io/pims/clientpatient-api/api/v1/ping
```

**500 Internal Server Error:**
```bash
# Issue: Application error in ClientPatient API pods
# Check: kubectl logs for dev-clientpatient-api pods
# Check: Database connectivity and configuration
```

#### **8. Real-World Testing Example**

**Postman Collection Structure:**
```
📁 ClientPatient API Collection
├── 🔧 Environment Setup
│   ├── Get Bearer Token
│   └── Set Base URL
├── 🏥 Health Checks  
│   └── GET /api/v1/ping
├── 👥 Client Management
│   ├── GET /api/v1/clients
│   ├── POST /api/v1/clients
│   └── PUT /api/v1/clients/{id}
└── 🐕 Patient Management
    ├── GET /api/v1/patients
    └── POST /api/v1/patients
```

**Pre-request Script (Auto-token):**
```javascript
// Automatically get fresh token if expired
if (!pm.environment.get("bearer_token") || 
    pm.environment.get("token_expires") < Date.now()) {
    
    // Make M2M token request
    pm.sendRequest({
        url: pm.environment.get("auth_url"),
        method: 'POST',
        header: {
            'Content-Type': 'application/json'
        },
        body: {
            mode: 'raw',
            raw: JSON.stringify({
                client_id: pm.environment.get("client_id"),
                client_secret: pm.environment.get("client_secret"),
                grant_type: "client_credentials"
            })
        }
    }, function(err, response) {
        if (response.json().access_token) {
            pm.environment.set("bearer_token", response.json().access_token);
            pm.environment.set("token_expires", Date.now() + (response.json().expires_in * 1000));
        }
    });
}
```

**This testing approach validates the entire production flow: Postman → Kong Gateway → ClusterIP Service → API Pods!**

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

*This guide connects theoretical Kubernetes knowledge with real-world enterprise implementation patterns used in the Pulse platform.*