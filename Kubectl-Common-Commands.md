docker build -t iyusuf/py-backend:v1 -f Dockerfile .
docker tag iyusuf/py-backend:v1 iyusuf/py-backend:v1
docker push iyusuf/py-backend:v1

# Apply the kubernetes deployment
kubectl apply -f Backend-Deployment-Service.yaml

# To redeploy a pod
kubectl rollout restart deployment <<deployment name>> -n <<name space>>
kubectl rollout restart deployment py-backend -n samehost-3tier


# Trouble shoot ErrImagePull
- First get all from name space
 kubectl get all -n samehost-3tier
 
kubectl describe pod py-backend-5b9d4fd74d-nw7br -n samehost-3tier


# Delete a specific resources
kubectl delete deployment fastapi-backend -n samehost-3tier
kubectl delete service fastapi-backend -n samehost-3tier
kubectl delete all -l app=fastapi-backend -n samehost-3tier

# Docker run to test locally
docker run -d -p 8000:8000 --name py-backend-container iyusuf/py-backend:v1