# SECTION 5: Terraform Infrastructure Implementation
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
## Repository Structure & Management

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