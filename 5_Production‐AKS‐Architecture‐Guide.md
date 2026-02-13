# SECTION 5: Terraform Infrastructure Implementation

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

## Terraform File Breakdown

### **main.tf - Primary Infrastructure**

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

### **variables.tf - Configuration Parameters**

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

## Environment-Specific Configuration

### **dev-core.tfvars:**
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

### **prod-core.tfvars:**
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

## Infrastructure vs Application Deployment

### **Two-Layer Architecture**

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

### **Deployment Methods - Study vs Production Reality**

#### **What Pulse Production Actually Uses:**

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

#### **Understanding the Components:**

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

### **Comparison Matrix:**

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

## Production YAML Configuration

### **Real Configuration from Cirrus-ClientPatient-Microservice1:**

```yaml
# Real configuration from values.yaml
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

### **Why Two Harness Directories?**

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

---

*This guide connects theoretical Kubernetes knowledge with real-world enterprise implementation patterns used in the Pulse platform.*