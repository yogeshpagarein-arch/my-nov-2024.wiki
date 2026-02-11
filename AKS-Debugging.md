# AKS Debugging Developer Guide
*Real-Time Monitoring and Troubleshooting for Developers*

## Table of Contents
- [🔍 Kubernetes Resources Monitoring](#-kubernetes-resources-monitoring)
- [📊 Recent Infrastructure Changes & Activity Logs](#-recent-infrastructure-changes--activity-logs)
- [🚀 Workload Monitoring & Analysis](#-workload-monitoring--analysis)
- [📝 Real-Time Console Logs & Pod Debugging](#-real-time-console-logs--pod-debugging)
- [🏥 Production Troubleshooting Scenarios](#-production-troubleshooting-scenarios)
- [⚡ Quick Reference Commands](#-quick-reference-commands)

---

## 🔍 **Kubernetes Resources Monitoring**

### **Resource Overview Commands**

#### **Get the Big Picture**
```bash
# Check overall cluster health
kubectl get componentstatuses
kubectl get nodes -o wide

# See all resources in your namespace
kubectl get all -n dev-cirrus-clientpatient

# Check resource usage across cluster
kubectl top nodes
kubectl top pods --all-namespaces --sort-by=cpu
```

#### **Detailed Resource Analysis**
```bash
# Get detailed deployment information
kubectl describe deployment dev-clientpatient-api-deployment -n dev-cirrus-clientpatient

# Check replica sets (shows deployment history)
kubectl get replicasets -n dev-cirrus-clientpatient -o wide

# View service endpoints (which pods are serving traffic)
kubectl get endpoints -n dev-cirrus-clientpatient

# Check persistent volumes and storage
kubectl get pv,pvc -n dev-cirrus-clientpatient
```

#### **Resource Health Checks**
```bash
# Check if pods are ready and running
kubectl get pods -n dev-cirrus-clientpatient -o wide --show-labels

# Look for pods with issues
kubectl get pods --all-namespaces --field-selector=status.phase!=Running

# Check for pods that are restarting frequently
kubectl get pods --all-namespaces --sort-by='.status.containerStatuses[0].restartCount'
```

### **Resource Configuration Analysis**

#### **Environment Variables & Configurations**
```bash
# Check deployment environment variables
kubectl get deployment dev-clientpatient-api-deployment -n dev-cirrus-clientpatient -o yaml | grep -A 20 env:

# View ConfigMaps
kubectl get configmaps -n dev-cirrus-clientpatient
kubectl describe configmap <configmap-name> -n dev-cirrus-clientpatient

# Check secrets (values will be base64 encoded)
kubectl get secrets -n dev-cirrus-clientpatient
kubectl describe secret <secret-name> -n dev-cirrus-clientpatient
```

#### **Resource Limits & Requests**
```bash
# Check resource allocations
kubectl describe deployment dev-clientpatient-api-deployment -n dev-cirrus-clientpatient | grep -A 10 "Limits\|Requests"

# See actual resource usage vs limits
kubectl top pods -n dev-cirrus-clientpatient --containers

# Check for resource pressure on nodes
kubectl describe nodes | grep -A 5 "Allocated resources"
```

---

## 📊 **Recent Infrastructure Changes & Activity Logs**

### **Kubernetes Event Tracking**

#### **Recent Cluster Events**
```bash
# Get recent events (last 1 hour by default)
kubectl get events --sort-by='.lastTimestamp' -n dev-cirrus-clientpatient

# Filter events by type
kubectl get events --field-selector type=Warning -n dev-cirrus-clientpatient
kubectl get events --field-selector type=Normal -n dev-cirrus-clientpatient

# Get events for specific resource
kubectl get events --field-selector involvedObject.name=dev-clientpatient-api-deployment -n dev-cirrus-clientpatient

# Watch events in real-time
kubectl get events -w -n dev-cirrus-clientpatient
```

#### **Deployment & Rolling Update History**
```bash
# Check deployment rollout status
kubectl rollout status deployment/dev-clientpatient-api-deployment -n dev-cirrus-clientpatient

# View deployment history (shows previous versions)
kubectl rollout history deployment/dev-clientpatient-api-deployment -n dev-cirrus-clientpatient

# Get details of a specific rollout revision
kubectl rollout history deployment/dev-clientpatient-api-deployment --revision=2 -n dev-cirrus-clientpatient

# Check what triggered the last deployment
kubectl describe deployment dev-clientpatient-api-deployment -n dev-cirrus-clientpatient | grep -A 10 "Annotations"
```

### **Infrastructure Change Detection**

#### **Resource Modification Tracking**
```bash
# Check when resources were last modified
kubectl get deployments -n dev-cirrus-clientpatient -o custom-columns=NAME:.metadata.name,CREATED:.metadata.creationTimestamp,GENERATION:.metadata.generation

# View resource annotations (often contain deployment info)
kubectl get deployment dev-clientpatient-api-deployment -n dev-cirrus-clientpatient -o yaml | grep -A 20 annotations:

# Check for recent pod creation/deletion
kubectl get pods -n dev-cirrus-clientpatient -o custom-columns=NAME:.metadata.name,STATUS:.status.phase,AGE:.metadata.creationTimestamp --sort-by=.metadata.creationTimestamp
```

#### **Harness Deployment Tracking**
```bash
# Look for Harness deployment annotations
kubectl get deployment dev-clientpatient-api-deployment -n dev-cirrus-clientpatient -o yaml | grep -i "harness\|deployment"

# Check pod labels for deployment information
kubectl get pods -n dev-cirrus-clientpatient --show-labels | grep -i "deployment\|version"

# Check for deployment-related config maps
kubectl get configmaps -n dev-cirrus-clientpatient | grep -i "deploy\|config"
```

---

## 🚀 **Workload Monitoring & Analysis**

### **Service Health & Performance**

#### **Service Endpoint Testing**
```bash
# Test service connectivity
kubectl run test-connectivity --rm -i --tty --image=busybox --restart=Never -- /bin/sh
# Inside pod: wget -qO- http://dev-clientpatient-api-svc.dev-cirrus-clientpatient.svc.cluster.local/api/v1/ping

# Check service configuration
kubectl describe service dev-clientpatient-api-svc -n dev-cirrus-clientpatient

# Verify service endpoints are populated
kubectl get endpoints dev-clientpatient-api-svc -n dev-cirrus-clientpatient -o yaml
```

#### **Load Balancing & Traffic Distribution**
```bash
# Check which pods are serving traffic
kubectl get endpoints -n dev-cirrus-clientpatient -o wide

# Monitor pod readiness status
kubectl get pods -n dev-cirrus-clientpatient -o custom-columns=NAME:.metadata.name,READY:.status.conditions[?(@.type==\"Ready\")].status,RESTARTS:.status.containerStatuses[0].restartCount

# Check for unhealthy pods
kubectl get pods -n dev-cirrus-clientpatient --field-selector=status.phase!=Running
```

### **Application Performance Monitoring**

#### **Resource Usage Analysis**
```bash
# Real-time pod resource usage
kubectl top pods -n dev-cirrus-clientpatient --containers

# Historical resource usage (if metrics-server is available)
kubectl top pods -n dev-cirrus-clientpatient --sort-by=cpu
kubectl top pods -n dev-cirrus-clientpatient --sort-by=memory

# Check for resource throttling
kubectl describe pod <pod-name> -n dev-cirrus-clientpatient | grep -A 10 "State\|Restart"
```

#### **Health Check Status**
```bash
# Check readiness and liveness probe status
kubectl describe pod <pod-name> -n dev-cirrus-clientpatient | grep -A 10 "Readiness\|Liveness"

# Test health endpoints directly
kubectl exec -it <pod-name> -n dev-cirrus-clientpatient -- curl http://localhost:8080/api/v1/ping

# Check for probe failures in events
kubectl get events --field-selector reason=Unhealthy -n dev-cirrus-clientpatient
```

---

## 📝 **Real-Time Console Logs & Pod Debugging**

### **Live Log Monitoring**

#### **Real-Time Log Streaming**
```bash
# Follow logs from specific pod
kubectl logs -f <pod-name> -n dev-cirrus-clientpatient

# Follow logs from deployment (automatically switches to new pods)
kubectl logs -f deployment/dev-clientpatient-api-deployment -n dev-cirrus-clientpatient

# Follow logs from multiple pods
kubectl logs -f -l app=dev-clientpatient-api -n dev-cirrus-clientpatient

# Get logs with timestamps
kubectl logs --timestamps=true <pod-name> -n dev-cirrus-clientpatient
```

#### **Multi-Container Pod Debugging**
```bash
# List containers in a pod
kubectl get pod <pod-name> -n dev-cirrus-clientpatient -o jsonpath='{.spec.containers[*].name}'

# Get logs from specific container (useful for mesh sidecars)
kubectl logs <pod-name> -c <container-name> -n dev-cirrus-clientpatient

# Follow sidecar logs (mesh troubleshooting)
kubectl logs -f <pod-name> -c kuma-sidecar -n dev-cirrus-clientpatient
```

#### **Log Analysis & Filtering**
```bash
# Get logs from last N lines
kubectl logs --tail=100 <pod-name> -n dev-cirrus-clientpatient

# Get logs from specific time period
kubectl logs --since=1h <pod-name> -n dev-cirrus-clientpatient
kubectl logs --since=2024-02-11T10:00:00Z <pod-name> -n dev-cirrus-clientpatient

# Get logs from previous pod instance (if crashed)
kubectl logs --previous <pod-name> -n dev-cirrus-clientpatient
```

### **Interactive Pod Debugging**

#### **Pod Shell Access**
```bash
# Get shell access to pod
kubectl exec -it <pod-name> -n dev-cirrus-clientpatient -- /bin/bash

# Execute specific commands
kubectl exec <pod-name> -n dev-cirrus-clientpatient -- ps aux
kubectl exec <pod-name> -n dev-cirrus-clientpatient -- netstat -tlnp
kubectl exec <pod-name> -n dev-cirrus-clientpatient -- env | grep -i config

# Copy files from pod to local machine
kubectl cp <pod-name>:/path/to/file /local/path -n dev-cirrus-clientpatient
```

#### **Network Debugging**
```bash
# Test connectivity from pod
kubectl exec -it <pod-name> -n dev-cirrus-clientpatient -- curl -v http://google.com
kubectl exec -it <pod-name> -n dev-cirrus-clientpatient -- nslookup kubernetes.default

# Check open ports in pod
kubectl exec <pod-name> -n dev-cirrus-clientpatient -- netstat -tlnp

# Test service connectivity from pod
kubectl exec -it <pod-name> -n dev-cirrus-clientpatient -- curl http://dev-clientpatient-api-svc:80/api/v1/ping
```

### **Advanced Debugging Tools**

#### **Debug Container Deployment**
```bash
# Deploy debug pod with network tools
kubectl run netshoot --rm -it --image=nicolaka/netshoot -n dev-cirrus-clientpatient -- /bin/bash

# Deploy debug pod with curl/wget
kubectl run debug --rm -it --image=curlimages/curl -n dev-cirrus-clientpatient -- sh

# Create privileged debug pod (for system-level debugging)
kubectl run debug-privileged --rm -it --image=busybox --overrides='{"spec":{"hostNetwork":true,"hostPID":true,"securityContext":{"privileged":true}}}' -- /bin/sh
```

#### **Port Forwarding for Local Testing**
```bash
# Forward service port to local machine
kubectl port-forward service/dev-clientpatient-api-svc 8080:80 -n dev-cirrus-clientpatient

# Forward specific pod port
kubectl port-forward <pod-name> 8080:8080 -n dev-cirrus-clientpatient

# Forward with specific local interface
kubectl port-forward --address 0.0.0.0 service/dev-clientpatient-api-svc 8080:80 -n dev-cirrus-clientpatient
```

---

## 🏥 **Production Troubleshooting Scenarios**

### **Scenario 1: Service Not Responding**

#### **Step-by-Step Diagnosis**
```bash
# 1. Check if pods are running
kubectl get pods -n dev-cirrus-clientpatient

# 2. Check service endpoints
kubectl get endpoints dev-clientpatient-api-svc -n dev-cirrus-clientpatient

# 3. Test internal connectivity
kubectl run test-internal --rm -it --image=busybox -- wget -qO- http://dev-clientpatient-api-svc.dev-cirrus-clientpatient.svc.cluster.local/api/v1/ping

# 4. Check external gateway
curl https://api.dev.core.covetrus.com/pims/clientpatient-api/ping

# 5. Check for recent events
kubectl get events --sort-by='.lastTimestamp' -n dev-cirrus-clientpatient | head -20

# 6. Check pod logs for errors
kubectl logs -l app=dev-clientpatient-api --tail=50 -n dev-cirrus-clientpatient
```

### **Scenario 2: High Resource Usage**

#### **Performance Investigation**
```bash
# 1. Check current resource usage
kubectl top pods -n dev-cirrus-clientpatient --sort-by=cpu

# 2. Check resource limits vs usage
kubectl describe pod <pod-name> -n dev-cirrus-clientpatient | grep -A 10 "Limits\|Requests"

# 3. Check for memory/CPU pressure
kubectl get events --field-selector reason=FailedScheduling -n dev-cirrus-clientpatient

# 4. Check node resource pressure
kubectl describe nodes | grep -A 10 "Allocated resources"

# 5. Check for pod restarts due to OOM
kubectl get pods -n dev-cirrus-clientpatient -o custom-columns=NAME:.metadata.name,RESTARTS:.status.containerStatuses[0].restartCount,REASON:.status.containerStatuses[0].lastState.terminated.reason
```

### **Scenario 3: Deployment Issues**

#### **Rollout Problem Diagnosis**
```bash
# 1. Check rollout status
kubectl rollout status deployment/dev-clientpatient-api-deployment -n dev-cirrus-clientpatient

# 2. Check deployment events
kubectl describe deployment dev-clientpatient-api-deployment -n dev-cirrus-clientpatient

# 3. Check replica set issues
kubectl get replicasets -n dev-cirrus-clientpatient -o wide

# 4. Check for image pull issues
kubectl get events --field-selector reason=Failed -n dev-cirrus-clientpatient

# 5. Check pod startup issues
kubectl get events --field-selector reason=FailedMount -n dev-cirrus-clientpatient

# 6. Rollback if needed
kubectl rollout undo deployment/dev-clientpatient-api-deployment -n dev-cirrus-clientpatient
```

### **Scenario 4: Service Mesh Issues**

#### **Mesh Connectivity Problems**
```bash
# 1. Check if mesh is enabled
kubectl get pods -n dev-cirrus-clientpatient -o jsonpath='{.items[*].spec.containers[*].name}' | grep -i "sidecar\|envoy\|kuma"

# 2. Check mesh traffic permissions
kubectl get meshtrafficpermission -n dev-cirrus-clientpatient

# 3. Check sidecar logs
kubectl logs <pod-name> -c kuma-sidecar -n dev-cirrus-clientpatient

# 4. Test mesh connectivity
kubectl exec -it <azure-function-pod> -n dev-cirrus-clientpatient -- curl http://dev-clientpatient-api-svc:80/api/v1/ping

# 5. Check for mesh policy denials
kubectl logs <pod-name> -c kuma-sidecar -n dev-cirrus-clientpatient | grep -i "denied\|blocked\|forbidden"
```

---

## ⚡ **Quick Reference Commands**

### **Most Common Debug Commands**
```bash
# Quick health check
kubectl get pods,svc,endpoints -n dev-cirrus-clientpatient

# Quick log check
kubectl logs -l app=dev-clientpatient-api --tail=20 -n dev-cirrus-clientpatient

# Quick connectivity test
kubectl run test --rm -it --image=busybox -- wget -qO- http://dev-clientpatient-api-svc.dev-cirrus-clientpatient.svc.cluster.local/api/v1/ping

# Quick resource usage
kubectl top pods -n dev-cirrus-clientpatient

# Quick events check
kubectl get events --sort-by='.lastTimestamp' -n dev-cirrus-clientpatient | head -10
```

### **Emergency Debugging Aliases**
```bash
# Add these to your ~/.bashrc or PowerShell profile
alias kgp="kubectl get pods"
alias kgs="kubectl get services"
alias kge="kubectl get events --sort-by='.lastTimestamp'"
alias kd="kubectl describe"
alias kl="kubectl logs"
alias ke="kubectl exec -it"
alias kpf="kubectl port-forward"

# Usage examples:
kgp -n dev-cirrus-clientpatient
kl <pod-name> -n dev-cirrus-clientpatient
kd pod <pod-name> -n dev-cirrus-clientpatient
```

### **Real-World Debugging Workflow**
```bash
# 1. Quick status check
kubectl get all -n dev-cirrus-clientpatient

# 2. Check recent issues
kubectl get events --field-selector type=Warning -n dev-cirrus-clientpatient

# 3. Check logs for errors
kubectl logs -l app=dev-clientpatient-api --since=1h -n dev-cirrus-clientpatient | grep -i "error\|exception\|fail"

# 4. Test connectivity
kubectl run test-conn --rm -it --image=curlimages/curl -- curl -v http://dev-clientpatient-api-svc.dev-cirrus-clientpatient.svc.cluster.local/api/v1/ping

# 5. Check external access
curl -v https://api.dev.core.covetrus.com/pims/clientpatient-api/ping
```

---

**💡 Developer Tips:**
- Use `kubectl logs -f` to follow logs in real-time during deployments
- Always check events first - they show what Kubernetes is trying to do
- Use port-forward for local testing without exposing services publicly
- Keep a debug pod running in each namespace for quick connectivity tests
- Check both application logs and sidecar logs when using service mesh
- Use `kubectl top` to quickly identify resource pressure issues

*This guide focuses on practical debugging scenarios developers encounter daily when working with AKS clusters.*