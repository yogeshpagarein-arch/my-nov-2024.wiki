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

---

*This guide connects theoretical Kubernetes knowledge with real-world enterprise implementation patterns used in the Pulse platform.*