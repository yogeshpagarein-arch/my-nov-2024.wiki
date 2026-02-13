# Networking Basics to Advanced: Understanding Gateway Architecture

## **SECTION 1: Networking Fundamentals**

### What is DNS (Domain Name System)?

**Basic Concept:**
DNS translates human-readable domain names into IP addresses that computers can understand.

```
Example:
You type: google.com
DNS resolves to: 142.250.191.14
Your browser connects to: 142.250.191.14
```

**Types of DNS Records:**
- **A Record**: Points domain to IPv4 address (`example.com → 192.168.1.1`)
- **CNAME Record**: Points domain to another domain (`www.example.com → example.com`)
- **Host File**: Local DNS override on your computer

### What is Cloudflare?

**Cloudflare** is a **Content Delivery Network (CDN)** and **DNS service** that sits between users and your servers.

```
Without Cloudflare:
User → Your Server

With Cloudflare:
User → Cloudflare → Your Server
```

**Cloudflare Functions:**
1. **DNS Management**: Controls where domain names point
2. **Security**: Protects against DDoS attacks, bot traffic
3. **Performance**: Caches content, speeds up websites
4. **Load Balancing**: Distributes traffic across multiple servers

**Real Example:**
- Domain: `gateway-dev.cvetgss.io`
- Cloudflare manages where this domain points
- Can point to Azure Load Balancer, Kong Gateway, etc.

---

## **SECTION 2: Kong Gateway Fundamentals**

### What is Kong Gateway?

**Kong Gateway** is an **API Gateway** - think of it as a "smart traffic director" for API requests.

**Traditional Setup (No Gateway):**
```
Mobile App → Direct API Call → Database
Web App → Direct API Call → Database
External System → Direct API Call → Database
```

**With Kong Gateway:**
```
Mobile App ↘
Web App → Kong Gateway → API → Database
External System ↗
```

### General Purpose of Kong Gateway

**1. Single Entry Point:**
- All external traffic goes through one gateway
- Easier to manage and monitor

**2. Security:**
- Authentication (Who are you?)
- Authorization (What can you access?)
- Rate limiting (How many requests per minute?)

**3. Routing:**
- Routes requests to correct backend services
- Load balancing across multiple API instances

**4. Transformation:**
- Modify requests/responses
- Add headers, change formats

**Real Example:**
```
Request: https://gateway-dev.cvetgss.io/pims/clientpatient-api/api/v1/ping
Kong Gateway:
1. Receives request
2. Checks authentication
3. Looks up routing rules
4. Forwards to: dev-clientpatient-api-svc:8080
5. Returns response to user
```

---

## **SECTION 3: Internal vs External Gateway Configuration**

### Internal Gateway Configuration

**What "Internal Gateway is configured" means:**

```
URL: https://k8s-gateway-oss-internal-dev-us-c01.cvetgss.io
```

**Configuration Steps Completed:**
1. **Kong Gateway Pod** deployed in AKS cluster
2. **Internal Service** created with private IP (10.62.0.8)
3. **Host file entry** required for DNS resolution
4. **Route configurations** created in Kong

**Host File Entry Required:**
```
# Add to C:\Windows\System32\drivers\etc\hosts
10.62.0.8    k8s-gateway-oss-internal-dev-us-c01.cvetgss.io
```

**Why Host File?**
- Internal gateway uses private IP addresses
- Not accessible via public DNS
- Host file overrides DNS for your computer only

### External Gateway Configuration

**What "External Gateway NOT configured" means:**

```
URL: https://gateway-dev.cvetgss.io (NOT WORKING)
```

**Missing Configuration:**
1. **Public DNS Record**: Domain doesn't point to Kong Gateway
2. **Cloudflare Configuration**: Not pointing to correct endpoint
3. **Load Balancer Setup**: Azure Load Balancer not configured
4. **SSL Certificates**: HTTPS certificates not installed

---

## **SECTION 4: Cloudflare DNS Configuration**

### Current State: What Cloudflare Points To

**When we say "Currently CloudFlare doesn't point to the Kong endpoint":**

```
Current Configuration (WRONG):
gateway-dev.cvetgss.io → ??? (Not pointing to Kong Gateway)

Needed Configuration:
gateway-dev.cvetgss.io → Azure Load Balancer → Kong Gateway
```

### DNS Zone Configuration

**The CNAME record explanation:**
```
Next records were created in the public svetgss.io DNS zone:

Cluster name: k8s-aks-dev-us-c01-pr
CNAME record: k8s-aks-dev-us-c01-pr.cvetgss.io
CNAME value: k8s-ingress-ip-dev-us-c01-pr.centralus.cloudapp.azure.com
```

**What this means:**
- **CNAME record**: `k8s-aks-dev-us-c01-pr.cvetgss.io` (internal cluster DNS name)
- **Points to**: `k8s-ingress-ip-dev-us-c01-pr.centralus.cloudapp.azure.com` (Azure Load Balancer)
- **Purpose**: Routes traffic from DNS name to Azure Load Balancer

**Traffic Flow:**
```
1. User requests: gateway-dev.cvetgss.io
2. Cloudflare DNS: Points to Azure Load Balancer
3. Azure Load Balancer: Routes to Kong Gateway
4. Kong Gateway: Routes to API services
```

---

## **SECTION 5: Kong Gateway Route Configuration**

### What is dev-clientpatient-api-primary?

**dev-clientpatient-api-primary** is a **Kubernetes Service** that contains **Kong Gateway routing rules**.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: dev-clientpatient-api-primary
  annotations:
    konghq.com/service-config: |
      path: /pims/clientpatient-api/
      backend_service: dev-clientpatient-api-svc
spec:
  type: ClusterIP
  clusterIP: 10.234.241.251
```

**What it contains:**
- **Path mapping**: `/pims/clientpatient-api/` → routes requests with this path
- **Backend service**: `dev-clientpatient-api-svc` → where to forward requests
- **Authentication rules**: What tokens are required
- **Rate limiting**: How many requests allowed

### Kong Gateway Route Lookup Process

**"Kong Gateway looks up route in dev-clientpatient-api-primary":**

```
Step-by-step process:
1. Request arrives: /pims/clientpatient-api/api/v1/ping
2. Kong Gateway searches for route rules
3. Finds: dev-clientpatient-api-primary service
4. Reads annotation: "path: /pims/clientpatient-api/"
5. Matches path → Uses this route
6. Reads: "backend_service: dev-clientpatient-api-svc"
7. Forwards request to: dev-clientpatient-api-svc:8080
```

**Two Services Pattern:**
```
dev-clientpatient-api-primary (Route Config)
├── Contains: Routing rules, paths, authentication
└── Points to: dev-clientpatient-api-svc

dev-clientpatient-api-svc (Actual Service)
├── Contains: Load balancing, service discovery
└── Points to: API pods (your application)
```

---

## **SECTION 6: External Gateway Setup Process**

### How to Configure External Gateway

**Current Problem:**
```
External Gateway 404: No ingress route configured from CloudFlare to Kong Gateway
```

**Required Configuration Steps:**

**Step 1: Azure Load Balancer Setup**
```yaml
# Create Azure Load Balancer with public IP
apiVersion: v1
kind: Service
metadata:
  name: kong-gateway-external
spec:
  type: LoadBalancer
  loadBalancerIP: <PUBLIC_IP>
  ports:
  - port: 443
    targetPort: 8443
  selector:
    app: kong-gateway
```

**Step 2: Cloudflare DNS Configuration**
```
Add DNS Record in Cloudflare:
Name: gateway-dev
Type: CNAME
Value: k8s-ingress-ip-dev-us-c01-pr.centralus.cloudapp.azure.com
TTL: Auto
```

**Step 3: Kong Gateway Route Configuration**
```yaml
# Same route config as internal gateway
metadata:
  name: dev-clientpatient-api-primary
  annotations:
    konghq.com/service-config: |
      path: /pims/clientpatient-api/
      backend_service: dev-clientpatient-api-svc
```

**Step 4: SSL Certificate Setup**
```
Configure SSL certificate for:
- gateway-dev.cvetgss.io
- Install in Kong Gateway
- Enable HTTPS termination
```

---

## **SECTION 7: Traffic Flow Comparison**

### Internal Gateway (Working)

```
Developer → VPN → Host File → Private IP (10.62.0.8) → Kong Gateway → API
```

**Requirements:**
- VPN connection
- Host file entry
- Access to private network

### External Gateway (Not Working - Setup Required)

```
Internet → Cloudflare → Azure Load Balancer → Kong Gateway → API
```

**Missing Components:**
- Azure Load Balancer with public IP
- Cloudflare DNS pointing to Load Balancer
- SSL certificates
- Kong Gateway external service configuration

### Service Mesh (Internal API Communication)

```
API Pod → Service Mesh → dev-clientpatient-api-svc → API Pod
```

**Bypasses Kong Gateway entirely for internal communication**

---

## **SECTION 8: Architecture Summary**

### Current State

```
✅ WORKING:
- Internal Gateway (private network only)
- Service Mesh (pod-to-pod communication)
- Kong Gateway routing rules

❌ NOT WORKING:
- External Gateway (public internet access)
- Cloudflare DNS configuration
- Azure Load Balancer for external access
- API pods (currently shut down)
```

### Target Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                       Internet Users                            │
└─────────────────────┬───────────────────────────────────────────┘
                      │
┌─────────────────────▼───────────────────────────────────────────┐
│                   Cloudflare CDN                                │
│ ┌─────────────────────────────────────────────────────────────┐ │
│ │ DNS: gateway-dev.cvetgss.io                                 │ │
│ │ Points to: Azure Load Balancer                              │ │
│ └─────────────────────────────────────────────────────────────┘ │
└─────────────────────┬───────────────────────────────────────────┘
                      │
┌─────────────────────▼───────────────────────────────────────────┐
│                  Azure Load Balancer                            │
│ ┌─────────────────────────────────────────────────────────────┐ │
│ │ Public IP: 52.x.x.x                                         │ │
│ │ SSL Termination: HTTPS → HTTP                               │ │
│ └─────────────────────────────────────────────────────────────┘ │
└─────────────────────┬───────────────────────────────────────────┘
                      │
┌─────────────────────▼───────────────────────────────────────────┐
│                    AKS Cluster                                  │
│ ┌─────────────────────────────────────────────────────────────┐ │
│ │                 Kong Gateway                                │ │
│ │ ┌─────────────────────────────────────────────────────────┐ │ │
│ │ │ Route Lookup: dev-clientpatient-api-primary            │ │ │
│ │ │ Forward to: dev-clientpatient-api-svc                  │ │ │
│ │ └─────────────────────────────────────────────────────────┘ │ │
│ └─────────────────────┬───────────────────────────────────────┘ │
│                       │                                         │
│ ┌─────────────────────▼───────────────────────────────────────┐ │
│ │              API Services                                   │ │
│ │ ┌─────────────────────────────────────────────────────────┐ │ │
│ │ │ ClientPatient API Pods                                  │ │ │
│ │ │ ├── Pod 1: covetrus/clientpatient-api:latest           │ │ │
│ │ │ ├── Pod 2: covetrus/clientpatient-api:latest           │ │ │
│ │ │ └── Pod 3: covetrus/clientpatient-api:latest           │ │ │
│ │ └─────────────────────────────────────────────────────────┘ │ │
│ └─────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
```

---

*This guide explains the complete networking architecture from basic DNS concepts to advanced Kong Gateway configuration in enterprise Kubernetes environments.*