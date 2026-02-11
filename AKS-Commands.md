# AKS Commands Wiki
*Comprehensive Command Reference for Azure Kubernetes Service*

## Table of Contents
- [🔐 Cluster Access & Authentication](#-cluster-access--authentication)
- [🏥 Cluster Health & Information](#-cluster-health--information)
- [🚀 Pod Creation & Management](#-pod-creation--management)
- [🌐 Service Creation & Networking](#-service-creation--networking)
- [🔍 Debugging & Troubleshooting](#-debugging--troubleshooting)
- [🌍 External Access & Testing](#-external-access--testing)
- [📊 Advanced Operations](#-advanced-operations)

---

## 🔐 **Cluster Access & Authentication**

### **Step-by-Step Initial Setup**

#### **1. Azure Authentication**
```bash
# Authenticate with Azure AD
az login

# Verify your login
az account show --output table

# List available subscriptions
az account list --output table
```

#### **2. Select Target Subscription**
```bash
# Set the subscription for Pulse DEV environment
az account set --subscription fd20a199-980a-481e-ae1a-bbf734908912

# Alternative: Set using subscription name
az account set --subscription "Pulse Development"

# Verify subscription is set
az account show --query "name" --output tsv
```

#### **3. Get Cluster Credentials**
```bash
# Connect to DEV cluster (Cirrus-ClientPatient example)
az aks get-credentials --resource-group k8s-rg-dev-us-c01-pr --name k8s-aks-dev-us-c01-pr

# Optional: Overwrite existing config
az aks get-credentials --resource-group k8s-rg-dev-us-c01-pr --name k8s-aks-dev-us-c01-pr --overwrite-existing

# Convert to Azure AD authentication (Enterprise requirement)
kubelogin convert-kubeconfig -l azurecli
```

#### **4. Test Basic Access**
```bash
# Test cluster connectivity
kubectl cluster-info

# Check your authentication
kubectl auth whoami

# Verify you can access resources
kubectl get nodes
```

---

## 🏥 **Cluster Health & Information**

### **Cluster Overview Commands**

#### **Basic Cluster Information**
```bash
# Get cluster info (API server, DNS, etc.)
kubectl cluster-info

# Get cluster version information
kubectl version

# Get node information
kubectl get nodes
kubectl get nodes -o wide

# Detailed node information
kubectl describe nodes
```

#### **Namespace Overview**
```bash
# List all namespaces
kubectl get namespaces

# Focus on our Cirrus-ClientPatient namespace
kubectl get all -n dev-cirrus-clientpatient

# Get resources across all namespaces
kubectl get deployments --all-namespaces=true
kubectl get services --all-namespaces=true
kubectl get pods --all-namespaces=true
```

#### **System Health Checks**
```bash
# Check system pods
kubectl get pods -n kube-system

# Check Azure-specific components
kubectl get pods -n kube-system | grep azure

# Check cluster resources
kubectl top nodes
kubectl top pods --all-namespaces
```

---

## 🚀 **Pod Creation & Management**

### **Basic Pod Operations (From Our Study)**

#### **1. Simple Pod Creation**
```bash
# Create a simple nginx pod (basic example)
kubectl run nginx-pod --image=nginx --port=80

# Create an interactive pod for testing
kubectl run debug-pod --image=busybox --rm -it --command -- /bin/sh

# Create a pod with specific labels
kubectl run test-pod --image=nginx --labels="app=test,env=dev"
```

#### **2. Pod Management**
```bash
# List all pods
kubectl get pods

# List pods in specific namespace (our ClientPatient example)
kubectl get pods -n dev-cirrus-clientpatient

# Watch pods in real-time
kubectl get pods -w

# Get detailed pod information
kubectl describe pod <pod-name> -n dev-cirrus-clientpatient
```

#### **3. Pod Logs & Debugging**
```bash
# View pod logs
kubectl logs <pod-name> -n dev-cirrus-clientpatient

# Follow logs in real-time
kubectl logs -f <pod-name> -n dev-cirrus-clientpatient

# Get logs from previous pod instance (if crashed)
kubectl logs <pod-name> --previous -n dev-cirrus-clientpatient

# Execute commands inside a pod
kubectl exec -it <pod-name> -n dev-cirrus-clientpatient -- /bin/bash
```

### **Deployment Operations (Production Pattern)**

#### **1. Create Deployment (Like ClientPatient API)**
```bash
# Create a deployment (similar to what Harness does)
kubectl create deployment clientpatient-api --image=nginx --replicas=3

# Apply from YAML file
kubectl apply -f deployment.yaml

# Scale deployment
kubectl scale deployment clientpatient-api --replicas=5
```

#### **2. Monitor Deployments**
```bash
# Check deployment status
kubectl get deployments -n dev-cirrus-clientpatient

# Watch deployment rollout
kubectl rollout status deployment/dev-clientpatient-api-deployment -n dev-cirrus-clientpatient

# Get deployment history
kubectl rollout history deployment/dev-clientpatient-api-deployment -n dev-cirrus-clientpatient
```

---

## 🌐 **Service Creation & Networking**

### **Service Types (From Our Study)**

#### **1. ClusterIP Service (Internal Communication)**
```bash
# Create ClusterIP service (default type)
kubectl expose deployment clientpatient-api --port=80 --target-port=8080

# Create service from YAML
kubectl apply -f - <<EOF
apiVersion: v1
kind: Service
metadata:
  name: clientpatient-api-svc
  namespace: dev-cirrus-clientpatient
spec:
  type: ClusterIP
  selector:
    app: clientpatient-api
  ports:
    - port: 80
      targetPort: 8080
EOF
```

#### **2. NodePort Service (Node-Level Access)**
```bash
# Expose service on all nodes
kubectl expose deployment clientpatient-api --type=NodePort --port=80 --target-port=8080

# Check NodePort assignment
kubectl get services -n dev-cirrus-clientpatient
```

#### **3. LoadBalancer Service (External Access)**
```bash
# Create LoadBalancer service (in our case, this becomes Kong Gateway)
kubectl expose deployment clientpatient-api --type=LoadBalancer --port=80 --target-port=8080

# Check external IP assignment
kubectl get services -n dev-cirrus-clientpatient -w
```

### **Service Discovery & Testing**

#### **Test Internal Communication**
```bash
# Test from another pod (ClusterIP)
kubectl run test-pod --image=busybox --rm -it -- /bin/sh
# Inside pod: wget -qO- http://clientpatient-api-svc.dev-cirrus-clientpatient.svc.cluster.local

# Test service resolution
kubectl run test-pod --image=busybox --rm -it -- nslookup clientpatient-api-svc.dev-cirrus-clientpatient.svc.cluster.local
```

#### **Check Service Endpoints**
```bash
# See which pods are backing the service
kubectl get endpoints -n dev-cirrus-clientpatient

# Describe service for detailed info
kubectl describe service dev-clientpatient-api-svc -n dev-cirrus-clientpatient
```

---

## 🔍 **Debugging & Troubleshooting**

### **Network Diagnostics**

#### **Pod Connectivity Testing**
```bash
# Test pod-to-pod communication
kubectl exec -it <source-pod> -n dev-cirrus-clientpatient -- curl http://<target-service>:80

# Test external connectivity from pod
kubectl exec -it <pod-name> -n dev-cirrus-clientpatient -- curl -v https://google.com

# Check DNS resolution
kubectl exec -it <pod-name> -n dev-cirrus-clientpatient -- nslookup kubernetes.default
```

#### **Resource Investigation**
```bash
# Check resource utilization
kubectl top pods -n dev-cirrus-clientpatient
kubectl top nodes

# Check pod resource requests/limits
kubectl describe pod <pod-name> -n dev-cirrus-clientpatient | grep -A 10 "Requests"

# Check for resource constraints
kubectl get events -n dev-cirrus-clientpatient --sort-by='.lastTimestamp'
```

### **Permission Debugging**

#### **RBAC Testing**
```bash
# Check your permissions
kubectl auth can-i list deployments --namespace dev-cirrus-clientpatient
kubectl auth can-i create pods --namespace dev-cirrus-clientpatient
kubectl auth can-i "*" "*" --all-namespaces

# List your effective permissions
kubectl auth can-i --list --namespace dev-cirrus-clientpatient

# Check service account permissions
kubectl auth can-i list pods --as=system:serviceaccount:dev-cirrus-clientpatient:default
```

---

## 🌍 **External Access & Testing**

### **Private Endpoint Testing**

#### **Direct API Server Access**
```bash
# Test API server connectivity (requires VPN)
curl https://k8s-aks-dev-us-c01-pr-f44fv32n.84c916f8.privatelink.centralus.azmk8s.io -v -k

# Test with authentication
curl -H "Authorization: Bearer $(kubectl config view --raw -o jsonpath='{.users[0].user.token}')" \
  https://k8s-aks-dev-us-c01-pr-f44fv32n.84c916f8.privatelink.centralus.azmk8s.io/api/v1/namespaces -k
```

#### **Application Endpoint Testing**

**Internal Service Testing (ClusterIP):**
```bash
# Port-forward to test service locally
kubectl port-forward service/dev-clientpatient-api-svc 8080:80 -n dev-cirrus-clientpatient

# Test the forwarded port
curl http://localhost:8080/api/v1/ping
```

**External Service Testing (Kong Gateway):**
```bash
# Test via Kong Gateway (external access)
curl https://api.dev.core.covetrus.com/pims/clientpatient-api/ping

# Test with verbose output
curl -v -H "Authorization: Bearer <token>" \
  https://api.dev.core.covetrus.com/pims/clientpatient-api/api/v1/clients

# Test from Postman (Production Pattern)
# Method: GET
# URL: https://api.dev.core.covetrus.com/pims/clientpatient-api/api/v1/ping
# Headers: Authorization: Bearer <your-token>
```

### **Service Mesh Testing (Advanced)**

```bash
# Check service mesh proxy (if enabled)
kubectl get pods -n dev-cirrus-clientpatient -o jsonpath='{.items[*].spec.containers[*].name}'

# Test service-to-service communication
kubectl exec -it <pod-name> -n dev-cirrus-clientpatient -- \
  curl http://other-service.other-namespace.svc.cluster.local
```

---

## 📊 **Advanced Operations**

### **Configuration Management**

#### **ConfigMaps & Secrets**
```bash
# List configuration
kubectl get configmaps -n dev-cirrus-clientpatient
kubectl get secrets -n dev-cirrus-clientpatient

# View configuration details
kubectl describe configmap <configmap-name> -n dev-cirrus-clientpatient
kubectl get secret <secret-name> -o yaml -n dev-cirrus-clientpatient
```

#### **Environment Variables**
```bash
# Check pod environment variables
kubectl exec <pod-name> -n dev-cirrus-clientpatient -- env | grep -i config

# View deployment environment
kubectl get deployment dev-clientpatient-api-deployment -o yaml -n dev-cirrus-clientpatient | grep -A 20 env:
```

### **Ingress & Routing**

#### **Kong Gateway Integration**
```bash
# Check ingress configuration
kubectl get ingress -n dev-cirrus-clientpatient
kubectl describe ingress <ingress-name> -n dev-cirrus-clientpatient

# View Kong-specific resources
kubectl get kongingress -n dev-cirrus-clientpatient
kubectl get kongplugin -n dev-cirrus-clientpatient
```

### **Monitoring & Observability**

#### **Resource Monitoring**
```bash
# Check resource usage
kubectl top pods -n dev-cirrus-clientpatient --containers
kubectl top nodes --sort-by=cpu

# Check resource quotas
kubectl get resourcequota -n dev-cirrus-clientpatient
kubectl describe resourcequota -n dev-cirrus-clientpatient
```

#### **Health Checks**
```bash
# Test readiness/liveness probes
kubectl describe pod <pod-name> -n dev-cirrus-clientpatient | grep -A 5 "Liveness\|Readiness"

# Check probe endpoints directly
kubectl exec -it <pod-name> -n dev-cirrus-clientpatient -- curl http://localhost:8080/api/v1/ping
```

---

## 🎯 **Real Production Example: Cirrus-ClientPatient**

### **Complete Workflow**

#### **1. Connect to Cluster**
```bash
az login
az account set --subscription fd20a199-980a-481e-ae1a-bbf734908912
az aks get-credentials --resource-group k8s-rg-dev-us-c01-pr --name k8s-aks-dev-us-c01-pr
kubelogin convert-kubeconfig -l azurecli
```

#### **2. Explore ClientPatient Service**
```bash
# Check the namespace
kubectl get all -n dev-cirrus-clientpatient

# Focus on specific resources we see in Dynatrace
kubectl get deployment dev-clientpatient-api-deployment -n dev-cirrus-clientpatient -o wide
kubectl get service dev-clientpatient-api-svc -n dev-cirrus-clientpatient -o wide
kubectl describe ingress dev-clientpatient-api-primary -n dev-cirrus-clientpatient
```

#### **3. Test Internal Communication**
```bash
# Port-forward to test locally
kubectl port-forward service/dev-clientpatient-api-svc 8080:80 -n dev-cirrus-clientpatient

# In another terminal:
curl http://localhost:8080/api/v1/ping
```

#### **4. Test External Access**
```bash
# Via Kong Gateway (production route)
curl https://api.dev.core.covetrus.com/pims/clientpatient-api/ping

# Check routing configuration
kubectl describe ingress dev-clientpatient-api-primary -n dev-cirrus-clientpatient
```

#### **5. Debug if Issues**
```bash
# Check pod health
kubectl get pods -n dev-cirrus-clientpatient
kubectl logs <pod-name> -n dev-cirrus-clientpatient

# Check service endpoints
kubectl get endpoints -n dev-cirrus-clientpatient
kubectl describe service dev-clientpatient-api-svc -n dev-cirrus-clientpatient

# Check recent events
kubectl get events -n dev-cirrus-clientpatient --sort-by='.lastTimestamp'
```

---

## 🚨 **Emergency Commands**

### **Quick Diagnostics**
```bash
# Overall cluster health
kubectl get componentstatuses
kubectl get events --sort-by='.lastTimestamp' | head -20

# Resource pressure
kubectl describe nodes | grep -A 5 "Allocated resources"
kubectl top nodes
kubectl top pods --all-namespaces --sort-by=cpu

# Network connectivity
kubectl run netshoot --rm -it --image=nicolaka/netshoot -- /bin/bash
```

### **Emergency Access**
```bash
# Create debug pod with elevated privileges
kubectl run debug --rm -it --image=busybox --overrides='{"spec":{"hostNetwork":true,"hostPID":true}}' -- /bin/sh

# Emergency port-forward
kubectl port-forward pod/<any-running-pod> 8080:8080 -n dev-cirrus-clientpatient
```

---

**💡 Pro Tips:**
- Always use `-n namespace` to specify the namespace
- Use `--dry-run=client -o yaml` to generate YAML without applying
- Add `-w` flag to watch resources in real-time
- Use `kubectl explain` to understand resource fields
- Remember VPN connection is required for private clusters

*This wiki follows the exact learning progression from our original AKS study, adapted for real Pulse production environment.*