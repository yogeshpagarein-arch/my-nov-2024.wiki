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

### Understanding Host File (Local DNS Override)

**What is a Host File?**
The host file is a **local text file on your computer** that acts as a **manual DNS override**. It tells your computer "when you see this domain name, use this IP address instead of asking DNS servers."

**Location of Host Files:**
```
Windows: C:\Windows\System32\drivers\etc\hosts
Mac/Linux: /etc/hosts
```

**How Host File Works:**

**Normal DNS Resolution:**
```
1. You type: google.com
2. Computer asks DNS server: "What IP is google.com?"
3. DNS server responds: "142.250.191.14"
4. Computer connects to: 142.250.191.14
```

**With Host File Override:**
```
1. You type: google.com
2. Computer checks HOST FILE FIRST
3. Host file says: "google.com is 192.168.1.100"
4. Computer connects to: 192.168.1.100 (ignores real DNS)
```

**Real Example - Internal Gateway:**
```
# Host file entry:
10.62.0.8    k8s-gateway-oss-internal-dev-us-c01.cvetgss.io

What happens:
1. You type: https://k8s-gateway-oss-internal-dev-us-c01.cvetgss.io
2. Computer checks host file
3. Finds entry: points to 10.62.0.8
4. Computer connects to private IP: 10.62.0.8
5. Bypasses public DNS entirely
```

**Why Use Host File for Internal Gateway?**

**Problem:**
- Internal gateway uses private IP addresses (10.62.0.8)
- Private IPs are not accessible from public DNS
- Domain `k8s-gateway-oss-internal-dev-us-c01.cvetgss.io` doesn't exist in public DNS

**Solution:**
```
# Add to host file:
10.62.0.8    k8s-gateway-oss-internal-dev-us-c01.cvetgss.io

Now your computer knows:
- This domain = private IP 10.62.0.8
- Only works when connected to VPN
- Only affects YOUR computer
```

**Host File Format:**
```
# IP Address    Domain Name    [Optional Aliases]
127.0.0.1       localhost
10.62.0.8       k8s-gateway-oss-internal-dev-us-c01.cvetgss.io
10.62.128.8     k8s-gateway-oss-internal-qa-us-c01.cvetgss.io
```

**Host File Priority:**
```
Priority Order (Highest to Lowest):
1. HOST FILE (your computer)
2. DNS Cache (temporary storage)
3. DNS Servers (public/corporate DNS)
4. Root DNS Servers (internet infrastructure)
```

**Common Host File Use Cases:**
- Development/Testing: Point domains to local servers
- Corporate Internal Services: Access private company services
- Blocking Websites: Redirect unwanted sites to localhost
- Bypass DNS Issues: Direct IP when DNS is broken

**Important Host File Rules:**
- Must save file as Administrator/root
- Use proper IP format (IPv4: 192.168.1.1)
- Test changes with `ping` command
- Add comments with `#` to explain entries

**How to Edit Host File (Windows):**
```powershell
# 1. Open PowerShell as Administrator
# 2. Open host file in notepad
notepad C:\Windows\System32\drivers\etc\hosts

# 3. Add entry
10.62.0.8    k8s-gateway-oss-internal-dev-us-c01.cvetgss.io

# 4. Save file
# 5. Test connection
ping k8s-gateway-oss-internal-dev-us-c01.cvetgss.io
```

**Verification Commands:**
```powershell
# Check if host file entry works
ping k8s-gateway-oss-internal-dev-us-c01.cvetgss.io

# Expected result:
# Reply from 10.62.0.8: bytes=32 time<1ms TTL=64

# Clear DNS cache (if needed)
ipconfig /flushdns
```

**Security Considerations:**
- Host file changes require Administrator privileges
- Malware often modifies host files to redirect traffic
- Corporate policies may restrict host file modifications
- Changes affect entire computer, all users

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

### Kong Gateway Service Architecture Pattern

**What We Studied vs Production Reality:**

**What We Studied (Simple Architecture):**
```
Kong Gateway Pod → One ClusterIP service for internal communication
└── ClusterIP Service → API Pods
```

**Production Pattern (Dual ClusterIP for YOUR ClientPatient API):**
```
AKS Cluster (k8s-aks-dev-us-c01-pr)
├── Kong Gateway Pods (in kong-gateway-oss-internal namespace) ← Separate gateway pods
├── Kong Gateway Pods (in dev-kong-ent namespace) ← Separate gateway pods
└── YOUR ClientPatient API:
    ├── dev-clientpatient-api-svc (ClusterIP: 10.234.241.80) ← Your actual API pods
    └── dev-clientpatient-api-primary (ClusterIP: 10.234.241.251) ← Route config for Kong Gateway
```

**IMPORTANT CLARIFICATION:**

**Kong Gateway Pods are SEPARATE from your ClientPatient API pods:**

1. **Kong Gateway Pods**: 
   - Run in `kong-gateway-oss-internal` namespace (Internal Gateway)
   - Run in `dev-kong-ent` namespace (External Gateway)
   - These are the actual Kong Gateway application pods

2. **Your ClientPatient API Pods**:
   - Run in `dev-cirrus-clientpatient` namespace
   - Your C# microservice application
   - Behind `dev-clientpatient-api-svc` service

3. **Route Configuration Service (BELONGS TO YOUR API):**
   - `dev-clientpatient-api-primary` is **part of your ClientPatient microservice**
   - **Not part of Kong Gateway pods**
   - Contains Kong Gateway routing configuration
   - Kong Gateway **reads** this configuration to know how to route to your API
   - Points to your actual service: `dev-clientpatient-api-svc`

**Traffic Flow:**
```
Request → Kong Gateway Pods → dev-clientpatient-api-primary (reads config) → dev-clientpatient-api-svc → Your API Pods
```

**Why This Architecture is More Complex:**

**1. Separation of Concerns:**
- **Route Configuration Service**: Contains Kong Gateway routing rules, paths, authentication
- **Actual Traffic Service**: Handles load balancing and service discovery to pods

**2. Real-World Production Needs:**
- **Security**: Different authentication rules for different routes
- **Flexibility**: Multiple routing configurations can point to same backend
- **Monitoring**: Separate metrics for routing vs actual service performance
- **Updates**: Can update routing rules without affecting service endpoints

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

### Understanding Gateway Architecture in AKS

**Yes, both Internal and External Gateways are part of AKS!**

**AKS Cluster Structure:**
```
k8s-aks-dev-us-c01-pr (Your AKS Cluster)
├── kong-gateway-oss-internal namespace
│   └── Kong Gateway Pods (Internal) ← OSS version for development
├── dev-kong-ent namespace  
│   └── Kong Gateway Pods (External) ← Enterprise version for production
├── dev-cirrus-clientpatient namespace
│   └── Your ClientPatient API Pods ← Your actual microservice
└── Other namespaces with other microservices...
```

**What are Internal vs External Gateways?**

**Internal Gateway Configuration:**
- **Purpose**: Development and internal testing access
- **Namespace**: `kong-gateway-oss-internal` 
- **Access**: Private network only (VPN required)
- **URL**: `k8s-gateway-oss-internal-dev-us-c01.cvetgss.io`
- **Kong Version**: OSS (Open Source)

**External Gateway Configuration:**
- **Purpose**: Production internet-facing access
- **Namespace**: `dev-kong-ent`
- **Access**: Public internet (when configured)
- **URL**: `gateway-dev.cvetgss.io`
- **Kong Version**: Enterprise (advanced features)

### Understanding Gateway Architecture in AKS

**Yes, both Internal and External Gateways are part of AKS!**

**AKS Cluster Structure:**
```
k8s-aks-dev-us-c01-pr (Your AKS Cluster)
├── kong-gateway-oss-internal namespace
│   └── Kong Gateway Pods (Internal) ← OSS version for development
├── dev-kong-ent namespace  
│   └── Kong Gateway Pods (External) ← Enterprise version for production
├── dev-cirrus-clientpatient namespace
│   └── Your ClientPatient API Pods ← Your actual microservice
└── Other namespaces with other microservices...
```

**What are Internal vs External Gateways?**

**Internal Gateway Configuration:**
- **Purpose**: Development and internal testing access
- **Namespace**: `kong-gateway-oss-internal` 
- **Access**: Private network only (VPN required)
- **URL**: `k8s-gateway-oss-internal-dev-us-c01.cvetgss.io`
- **Kong Version**: OSS (Open Source)

**External Gateway Configuration:**
- **Purpose**: Production internet-facing access
- **Namespace**: `dev-kong-ent`
- **Access**: Public internet (when configured)
- **URL**: `gateway-dev.cvetgss.io`
- **Kong Version**: Enterprise (advanced features)

### Internal Gateway Configuration

**What "Internal Gateway is configured" means:**

```
URL: https://k8s-gateway-oss-internal-dev-us-c01.cvetgss.io
```

**Configuration Steps Completed:**
1. **Kong Gateway Pod** deployed in AKS cluster (namespace: `kong-gateway-oss-internal`)
2. **Internal Service** created with private IP (10.62.0.8)
3. **Host file entry** required for DNS resolution
4. **Route configurations** created in Kong

### Kong Gateway Deployments in AKS Cluster

**Production Kong Gateway Configuration:**

| Cluster | Gateway Type | Product Type | Namespace | IngressClass |
|---------|-------------|-------------|-----------|-------------|
| k8s-aks-dev-us-c01-pr | External | Enterprise | dev-kong-ent | kong-ent-azure |
| k8s-aks-dev-us-c01-pr | Internal | OSS | kong-gateway-oss-internal | kong-gateway-oss-internal |

**What This Means:**

**External Gateway (Enterprise):**
- **Namespace**: `dev-kong-ent`
- **Product**: Kong Enterprise (advanced features, plugins, authentication)
- **Access**: Public internet via `gateway-dev.cvetgss.io`
- **IngressClass**: `kong-ent-azure` (Azure-optimized configuration)
- **Status**: ❌ NOT configured (missing Cloudflare/Load Balancer setup)

**Internal Gateway (OSS):**
- **Namespace**: `kong-gateway-oss-internal`
- **Product**: Kong OSS (Open Source, basic features)
- **Access**: Private network via `k8s-gateway-oss-internal-dev-us-c01.cvetgss.io`
- **IngressClass**: `kong-gateway-oss-internal` (Internal-only configuration)
- **Status**: ✅ Working (requires VPN + host file)

**Why Two Different Kong Gateways?**

**Enterprise vs OSS:**
- **Enterprise**: Production-ready with advanced security, monitoring, plugins
- **OSS**: Basic gateway functionality for development and internal testing

**External vs Internal:**
- **External**: Internet-facing with full security stack
- **Internal**: Development/debugging access with simplified configuration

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

**Traffic Flow (Clarified):**
```
1. User requests: gateway-dev.cvetgss.io
2. Cloudflare DNS: Points to Azure Load Balancer (for Kong Gateway External pods)
3. Azure Load Balancer: Routes to Kong Gateway External pods (dev-kong-ent namespace)
4. Kong Gateway External: Reads route config from dev-clientpatient-api-primary
5. Kong Gateway External: Forwards to dev-clientpatient-api-svc (your API)
6. dev-clientpatient-api-svc: Load balances to your ClientPatient API pods
```

**Key Relationships:**
- **Cloudflare**: Only manages DNS for Kong Gateway External access (not your API directly)
- **Azure Load Balancer**: Only serves Kong Gateway External pods (dev-kong-ent), not your API directly
- **dev-clientpatient-api-primary**: Belongs to your API but contains Kong routing config
- **dev-clientpatient-api-svc**: Your actual API service (ClusterIP: 10.234.241.80)

---

## **SECTION 5: Kong Gateway Route Configuration**

### What is dev-clientpatient-api-primary?

**dev-clientpatient-api-primary** is a **Kubernetes Service that belongs to YOUR ClientPatient API** (not Kong Gateway) but contains **routing configuration for Kong Gateway**.

**Key Points:**
- **Owner**: Part of your ClientPatient microservice deployment
- **Purpose**: Contains route configuration that Kong Gateway reads
- **Function**: Tells Kong Gateway how to route requests to your API
- **Namespace**: Lives in your `dev-cirrus-clientpatient` namespace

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

**Answer to your question: YES, dev-clientpatient-api-primary just contains route configuration that Kong Gateway reads and forwards requests to dev-clientpatient-api-svc**

**dev-clientpatient-api-primary is part of ClientPatient API only (not Kong Gateway Pod)**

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

## **SECTION 6A: Internal Gateway Setup Process (Already Completed)**

### What Was Already Done to Make Internal Gateway Work

**Internal Gateway is already working because these steps were completed:**

**Step 1: Kong Gateway OSS Deployment**
```yaml
# Kong Gateway OSS deployed in AKS cluster
apiVersion: apps/v1
kind: Deployment
metadata:
  name: kong-gateway-oss
  namespace: kong-gateway-oss-internal  # Internal gateway namespace
spec:
  replicas: 1
  selector:
    matchLabels:
      app: kong-gateway-oss
```

**Step 2: Internal Service Creation**
```yaml
# Internal service with private IP
apiVersion: v1
kind: Service
metadata:
  name: kong-gateway-oss-internal-service
  namespace: kong-gateway-oss-internal
spec:
  type: ClusterIP
  clusterIP: 10.62.0.8  # Private IP within AKS cluster
  ports:
  - port: 80
    targetPort: 8000
```

**Step 3: Route Configuration (Your API)**
```yaml
# Your ClientPatient API route config (already exists)
apiVersion: v1
kind: Service
metadata:
  name: dev-clientpatient-api-primary
  namespace: dev-cirrus-clientpatient
  annotations:
    konghq.com/service-config: |
      path: /pims/clientpatient-api/
      backend_service: dev-clientpatient-api-svc
```

**Step 4: Why Host File Entry is Needed**
```
# Required host file entry:
10.62.0.8    k8s-gateway-oss-internal-dev-us-c01.cvetgss.io

Reason: Private IP (10.62.0.8) is not accessible via public DNS
```

**Result: Internal Gateway Working**
- ✅ URL: `https://k8s-gateway-oss-internal-dev-us-c01.cvetgss.io`
- ✅ Access: VPN + Host file required
- ✅ Routes: Configured to forward to your ClientPatient API

---

## **SECTION 6B: External Gateway Setup Process (Still Required)**

### How to Configure External Gateway

**Current Problem:**
```
External Gateway 404: No ingress route configured from CloudFlare to Kong Gateway
```

**Required Configuration Steps:**

**Step 1: Azure Load Balancer Setup (For Kong Gateway External Access)**
```yaml
# This creates Azure Load Balancer that points to Kong Gateway External pods
apiVersion: v1
kind: Service
metadata:
  name: kong-gateway-external-service
  namespace: dev-kong-ent  # Kong Gateway External namespace
spec:
  type: LoadBalancer  # This creates Azure Load Balancer automatically
  loadBalancerIP: <PUBLIC_IP>
  ports:
  - port: 443
    targetPort: 8443
  selector:
    app: kong-gateway  # Points to Kong Gateway pods in dev-kong-ent
```

**What this means:**
- **Azure Load Balancer**: Automatically created by Kubernetes for Kong Gateway External service
- **Purpose**: Routes internet traffic to Kong Gateway External pods (dev-kong-ent namespace)
- **Not your API**: This Load Balancer serves Kong Gateway, not your ClientPatient API directly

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