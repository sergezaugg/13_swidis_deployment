# Local Kubernetes deployment with data service

### Examine k8s environment

```powershell
# check availabel nodes 
kubectl get nodes
# lists the storage types available in cluster
kubectl get storageclass
```

### Start (stop) app-stack

```powershell
# creates or update app-stack
kubectl apply -f k8s-service-nodeport/k-swidis-service-nodeport.yaml

# scale up or down (can make running browser sessions inconsistent)
kubectl scale deployment -l depl-mode=swidis-service,app=swidis-explorer --replicas=3 
kubectl scale deployment -l depl-mode=swidis-service,app=swidis-explorer --replicas=1   

# roll out new version (can make running browser sessions inconsistent)
kubectl rollout restart deployment swidis-explorer

# scale to zero (save computation)
kubectl scale deployment -l depl-mode=swidis-service --replicas=0

# Stop all application Pods
kubectl delete -f k8s-service-nodeport/k-swidis-service-nodeport.yaml
```

### Check running app

```powershell
# Display services and their exposed ports
kubectl get svc -l depl-mode=swidis-service
```
http://localhost:30218

```powershell
# Display deployments and status
kubectl get deployments -l depl-mode=swidis-service

# Display Pods and status
kubectl get pods -l app=swidis-explorer
kubectl get pods -l app=swidis-preproc
# ! template - u must adjust pod name 
kubectl logs swidis-preproc-7f9775d9b5-7db62
```

### Inspect PVC 

```powershell
# Display Persistent Volume Claims and status
kubectl get pvc
# inspect data dir mounted inside running container 
kubectl exec deployment/swidis-explorer -- ls -l /data
# ! template - u must adjust name of subdir
kubectl exec deployment/swidis-explorer -- ls -l /data/swidis_data20261231_103458
```
