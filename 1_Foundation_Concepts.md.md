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

*This guide connects theoretical Kubernetes knowledge with real-world enterprise implementation patterns used in the Pulse platform.*