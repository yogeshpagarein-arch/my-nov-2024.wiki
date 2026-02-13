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

---

## Gateway Testing & Validation

### **🧪 Complete Postman Testing Guide**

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

### Current Test Results Summary

| Access Method | URL | Status | Authentication |
|---------------|-----|--------|----------------|
| **App Service Direct** | `pims-clientpatient-api-dev.cvetgss.io` | ✅ Running | AuthZ token |
| **Internal Gateway** | `k8s-gateway-oss-internal-dev-us-c01.cvetgss.io` | ✅ Running | AuthZ token |
| **External Gateway** | `gateway-dev.cvetgss.io` | ❌ 404 Not Found | Auth0 + context_user_key |

### Testing Commands for Validation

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


