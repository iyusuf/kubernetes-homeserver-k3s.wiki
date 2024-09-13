# Some commons Docker and Kubernetes commands

## Docker works

- Docker build
```
docker build -t iyusuf/py-backend -f Dockerfile .
```
- Docker Tag
```
docker tag iyusuf/py-backend iyusuf/py-backend:v1
```
- Docker run to test locally
```
docker run -d -p 8000:8000 --name pyb iyusuf/py-backend:v1
```

- If test is successful, push it to docker hub
```
docker push iyusuf/py-backend:v1
```


## Kubernetes work

- Apply the kubernetes deployment
```
kubectl apply -f Backend-Deployment-Service.yaml
```

## To redeploy a pod
```
kubectl rollout restart deployment <<deployment name>> -n <<name space>>
kubectl rollout restart deployment py-backend -n samehost-3tier
```

## Trouble shoot ErrImagePull

- First get all from name space
```
kubectl get all -n samehost-3tier
kubectl describe pod py-backend-5b9d4fd74d-nw7br -n samehost-3tier
```


## Delete a specific resources
```
kubectl delete deployment fastapi-backend -n samehost-3tier
kubectl delete service fastapi-backend -n samehost-3tier
kubectl delete all -l app=fastapi-backend -n samehost-3tier
```



### Kubernetes Delete

```
kubectl delete namespaces --all --ignore-not-found=true --field-selector metadata.name!=kube-system,metadata.name!=kube-public,metadata.name!=default
kubectl delete all --all -n default
kubectl delete pv --all
kubectl delete clusterroles --all
kubectl delete clusterrolebindings --all
kubectl get all --all-namespaces
```

### Kubernetes Get
```
kubectl get pods --all-namespaces
kubectl get services --all-namespaces
kubectl get deployments --all-namespaces
kubectl get ingress --all-namespaces
kubectl get configmaps --all-namespaces
kubectl get secrets --all-namespaces
kubectl get pvc --all-namespaces
```

## Namespaces
```
kubectl config set-context $(kubectl config current-context) --namespace=<< the name space you want to make default >>
```


## Some shortcut way to create yaml definition files
### POD
Create an NGINX Pod

```
kubectl run nginx --image=nginx

```


Generate POD Manifest YAML file (-o yaml). Don't create it(--dry-run)
```
kubectl run nginx --image=nginx --dry-run=client -o yaml
```


###Deployment
####Create a deployment
```
kubectl create deployment --image=nginx nginx
```


Generate Deployment YAML file (-o yaml). Don't create it(--dry-run)
```
kubectl create deployment --image=nginx nginx --dry-run -o yaml
```


####Generate Deployment with 4 Replicas
```
kubectl create deployment nginx --image=nginx --replicas=4
```


You can also scale deployment using the kubectl scale command.
```
kubectl scale deployment nginx --replicas=4
```


Another way to do this is to save the YAML definition to a file and modify
```
kubectl create deployment nginx --image=nginx--dry-run=client -o yaml > nginx-deployment.yaml
```


You can then update the YAML file with the replicas or any other field before creating the deployment.



### Service
Create a Service named redis-service of type ClusterIP to expose pod redis on port 6379
```
kubectl expose pod redis --port=6379 --name redis-service --dry-run=client -o yaml
```
(This will automatically use the pod's labels as selectors)

Or
```
kubectl create service clusterip redis --tcp=6379:6379 --dry-run=client -o yaml (This will not use the pods' labels as selectors; instead it will assume selectors as app=redis. [You cannot pass in selectors as an option.](https://github.com/kubernetes/kubernetes/issues/46191) So it does not work well if your pod has a different label set. So generate the file and modify the selectors before creating the service)
```


Create a Service named nginx of type NodePort to expose pod nginx's port 80 on port 30080 on the nodes:
```
kubectl expose pod nginx --port=80 --name nginx-service --type=NodePort --dry-run=client -o yaml
```

> (This will automatically use the pod's labels as selectors, [but you cannot specify the node port](https://github.com/kubernetes/kubernetes/issues/25478). You have to generate a definition file and then add the node port in manually before creating the service with the pod.)

Or

```
kubectl create service nodeport nginx --tcp=80:80 --node-port=30080 --dry-run=client -o yaml
```

(This will not use the pods' labels as selectors)

Both the above commands have their own challenges. While one of it cannot accept a selector the other cannot accept a node port. I would recommend going with the `kubectl expose` command. If you need to specify a node port, generate a definition file using the same command and manually input the nodeport before creating the service.



[Reference:](https://kubernetes.io/docs/reference/kubectl/conventions/)