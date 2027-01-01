# Local Kubernetes deployment with data service



### Start app-stack

```bash
# creates or update app-stack
kubectl apply -f k8s-pvc-stack/01-swidis-storage.yaml
kubectl apply -f k8s-pvc-stack/02-swidis-preproc.yaml
kubectl apply -f k8s-pvc-stack/03-swidis-explorer-app.yaml
kubectl apply -f k8s-pvc-stack/04-swidis-nodeport.yaml
```

### Check running app

```bash
# inspect pvc
kubectl get pvc swidis-data
kubectl apply -f k8s-pvc-stack/01b-inspect-pvc.yaml
kubectl exec -it inspect-swidis-data -- sh
ls -lah /data
exit
kubectl delete -f k8s-pvc-stack/01b-inspect-pvc.yaml

# inspect preprocessing pod
kubectl get pods -l app=swidis,component=backend-preproc
kubectl logs swidis-preproc-xxxxxxxxxxx # adjust pod name !

# Display web-app pod(s) 
kubectl get pods -l app=swidis,component=frontend-explorer

# Display all deployments 
kubectl get deployments -l app=swidis

# Display services and exposed port
kubectl get svc -l app=swidis
```

### App runtime maintenance

```bash
# scale up or down (can make running browser sessions inconsistent)
kubectl scale deployment -l app=swidis,component=frontend-explorer --replicas=3 
kubectl scale deployment -l app=swidis,component=frontend-explorer --replicas=1   
# roll out new version (can make running browser sessions inconsistent)
kubectl rollout restart deployment swidis-explorer
# scale to zero (save computation)
kubectl scale deployment -l app=swidis,component=frontend-explorer --replicas=0
```

### Delete app-stack

```bash
kubectl delete -f k8s-pvc-stack/04-swidis-nodeport.yaml
kubectl delete -f k8s-pvc-stack/03-swidis-explorer-app.yaml
kubectl delete -f k8s-pvc-stack/02-swidis-preproc.yaml
kubectl delete -f k8s-pvc-stack/01-swidis-storage.yaml
```

### Examine k8s environment

```bash
# check available nodes 
kubectl get nodes
# lists the storage types available in cluster
kubectl get storageclass
```

### Trick - Inspect PVC dir mounted inside container

```bash
# inspect data dir mounted inside running container 
kubectl exec -it deployment/swidis-explorer -- sh 
ls -lah /data
exit
```