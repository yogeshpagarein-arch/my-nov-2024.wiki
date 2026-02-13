# Production AKS Architecture Guide
*Real-World Implementation of Kubernetes Concepts*

## Table of Contents

### **SECTION 1: Service Types & Internal Communication**
- [Production Service Architecture Pattern](#production-service-architecture-pattern)
- [Understanding the Dual Service Pattern](#understanding-the-dual-service-pattern)
- [Complete Traffic Flow Architecture](#complete-traffic-flow-architecture)

### **SECTION 2: Service Mesh (Internal Security)**
- [Service Mesh Architecture](#service-mesh-architecture)
- [Real Production Mesh Example](#real-production-mesh-example)
- [Complete Request Flow Examples](#complete-request-flow-examples)

### **SECTION 3: External Access (Kong Gateway)**
- [Kong Gateway Architecture](#kong-gateway-architecture)
- [Gateway Testing & Validation](#gateway-testing--validation)

---

## **SECTION 1: Service Types & Internal Communication**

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

### Service Exposure Pattern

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

### How This Connects to Our Study

**In Our Study:**
- One service per application
- Direct ClusterIP access
- Manual YAML management

**In Production:**
- Two services per application (standard + gateway config)
- Automated service creation via Harness templates

---

## **SECTION 2: Service Mesh (Internal Security)**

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

### Complete Request Flow Examples

#### **Example 1: Authorized Internal Request (Azure Function)**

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

#### **Example 2: Blocked Internal Request (Mesh Security)**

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

### Key Mesh Architecture Points

**🚨 Key Answer: Does Mesh Affect Gateway URLs?**

**NO! Here's exactly why:**

**🔒 Service Mesh (Kuma/Kong Mesh):**
- **Controls**: Pod-to-pod communication **INSIDE** the cluster
- **Does NOT affect**: External gateway URLs like `https://gateway-dev.cvetgss.io/pims/clientpatient-api/ping`

**Traffic Separation:**
```
Layer 1: External Access (Kong Gateway)
Internet → Kong Gateway → ClientPatient API
         ↑ Mesh has NO impact here

Layer 2: Internal Access (Service Mesh)  
Azure Function → Mesh Check → ClientPatient API
               ↑ Mesh policies apply here
```

---

## **SECTION 3: External Access (Kong Gateway)**

## Kong Gateway Architecture

### External vs Internal Gateway Access

Kong Gateway provides two access methods to the **same backend services**:

```
┌─────────────────────────────────────────────────────────────────┐
│                        AKS Cluster                              │
│                                                                 │
│  ┌──────────────────┐    ┌─────────────────────────────────────┐│
│  │   Kong Gateway   │    │        Backend Services            ││
│  │   (LoadBalancer) │────┤                                    ││
│  │                  │    │  ┌─────────────────────────────────┐││
│  │ Routes via       │    │  │dev-clientpatient-api-primary   ││
│  │ route configs    │    │  │(Kong Route: 10.234.241.251)    ││
│  │                  │    │  └─────────────────────────────────┘││
│  └──────────────────┘    │             │                      ││
│                          │             ▼                      ││
│                          │  ┌─────────────────────────────────┐││
│                          │  │dev-clientpatient-api-svc        ││
│                          │  │(ClusterIP: 10.234.241.80)      ││
│                          │  └─────────────────────────────────┘││
│                          │             │                      ││
│                          │             ▼                      ││
│                          │  ┌─────────────────────────────────┐││
│                          │  │ClientPatient API Pods           ││
│                          │  │(Your actual application)        ││
│                          │  └─────────────────────────────────┘││
│                          └─────────────────────────────────────┘│
└─────────────────────────────────────────────────────────────────┘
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
    │              │              │-dev.cvetgss│
    │              │              │.io         │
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

### Key Architecture Points

1. **Single Kong Gateway Pod** handles both external and internal traffic
2. **Same routing rules** apply to both entry points  
3. **Same backend ClusterIP services** for both access methods
4. **Different entry points** for security and performance reasons:
   - **External:** Restricted access through security layers
   - **Internal:** Direct access for development and troubleshooting

### Complete Traffic Flow with Your Services

**External Gateway Flow:**
```
Internet → Cloudflare → Azure Load Balancer → Kong Gateway → ClientPatient API ClusterIP
URL: https://gateway-dev.cvetgss.io/pims/clientpatient-api/api/v1/ping

1. Kong Gateway LoadBalancer receives request
2. Kong Gateway looks up route configuration in dev-clientpatient-api-primary (10.234.241.251)
3. Route config says: "Forward to dev-clientpatient-api-svc"  
4. Kong Gateway forwards to dev-clientpatient-api-svc (10.234.241.80:8080)
5. ClusterIP service load-balances to healthy API pods
6. API pod processes request and returns response
```

**Internal Gateway Flow:**
```
VPN/Corporate Network → Private IP → Kong Gateway → ClientPatient API ClusterIP
URL: https://k8s-gateway-oss-internal-dev-us-c01.cvetgss.io/pims/clientpatient-api/api/v1/ping

1. VPN connection provides access to private network
2. Host file resolves internal gateway URL to 10.62.0.8
3. Internal Kong Gateway receives request
4. Same routing logic: Forward to dev-clientpatient-api-svc (10.234.241.80:8080)
5. ClusterIP service load-balances to healthy API pods
6. API pod processes request and returns response
```

**🔍 Key Architecture Insight:**
```
Both Route to Same ClusterIP
Kong Gateway → ClientPatient API ClusterIP

External Gateway:  gateway-dev.cvetgss.io              → dev-clientpatient-api-svc:8080
Internal Gateway:  k8s-gateway-oss-internal-dev-us-c01 → dev-clientpatient-api-svc:8080
                                    ↓
                   Same Backend Services (ClientPatient API Pods)
```

---

## Gateway Testing & Validation

### **Comprehensive Test Results Matrix**

| Test # | Type | Pre-Requisite | URL | Input Passed | Reason | STATUS |
|--------|------|---------------|-----|--------------|---------|---------|
| **1.1** | App Service | host file entries + VPN<br/>10.204.15.68 pims-clientpatient-api-dev.cvetgss.io | https://pims-clientpatient-api-dev.cvetgss.io/api/v1/ping | Nothing Passed | | **Running** |
| **1.2** | Internal Gateway (Private Network Access) | host file entries + VPN<br/>10.62.0.8 k8s-gateway-oss-internal-dev-us-c01.cvetgss.io<br/>These are private IPs that bypass DNS and route directly to internal cluster IPs.<br/>VPN | https://k8s-gateway-oss-internal-dev-us-c01.cvetgss.io/pims/clientpatient-api/api/v1/ping | Nothing Passed | | **Running** |
| **1.3** | External Gateway | VPN | https://gateway-dev.cvetgss.io/pims/clientpatient-api/api/v1/ping | Nothing Passed | | **404 not found** |
| **2.1** | App Service | host file entries + VPN<br/>10.204.15.68 pims-clientpatient-api-dev.cvetgss.io | https://pims-clientpatient-api-dev.cvetgss.io/api/v1/clients/20FEF556-38FD-F011-832D-000D3AE2F64F | AuthZ token | because it isn't going through Kong gateway which does the AuthZ token exchange for you. | **200 OK** |
| **2.1.1** | App Service | host file entries + VPN<br/>10.204.15.68 pims-clientpatient-api-dev.cvetgss.io | https://gateway-dev.cvetgss.io/pims/clientpatient-api/api/v1/clients/20FEF556-38FD-F011-832D-000D3AE2F64F | auth0 token + contextuserkey + activepracticekey | Goin through Kong Gateway which does AuthZ for you | **200 OK** |
| **2.2** | Internal Gateway (Private Network Access) | host file entries + VPN<br/>10.62.0.8 k8s-gateway-oss-internal-dev-us-c01.cvetgss.io<br/>These are private IPs that bypass DNS and route directly to internal cluster IPs. | https://k8s-gateway-oss-internal-dev-us-c01.cvetgss.io/pims/clientpatient-api/api/v1/clients/15F57F66-455E-F011-8F7C-000D3AE513BB | AuthZ token | because it isn't going through Kong gateway which does the AuthZ token exchange for you. | **200 OK** |
| **2.3** | External Gateway | Need VPN | https://gateway-dev.cvetgss.io/pims/clientpatient-api/api/v1/clients/20FEF556-38FD-F011-832D-000D3AE2F64F | auth0+contextuser+activepractice key | | **404 not found** |

### **URL Structure Comparison & Test Results Summary**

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

### **DNS Configuration**

#### **External Gateway (Public DNS)**
```bash
# External gateway resolves via public DNS
nslookup gateway-dev.cvetgss.io
Server:  8.8.8.8
Address: 8.8.8.8#53

Name:    gateway-dev.cvetgss.io  
Address: 52.x.x.x  # Azure Load Balancer public IP
```

#### **Internal Gateway (Host File Required)**
```bash
# Internal gateway requires manual host file entry
# Windows: C:\Windows\System32\drivers\etc\hosts
# Linux/Mac: /etc/hosts

# Add to hosts file:
10.62.0.8    k8s-gateway-oss-internal-dev-us-c01.cvetgss.io
```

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

---

*This guide connects theoretical Kubernetes knowledge with real-world enterprise implementation patterns used in the Pulse platform.*