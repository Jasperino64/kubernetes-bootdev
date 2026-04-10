# kubernetes-bootdev

```bash
minikube start --extra-config "apiserver.cors-allowed-origins=["http://boot.dev"]"
minikube dashboard --port=63840

kubectl create deployment synergychat-web --image=docker.io/bootdotdev/synergychat-web:latest
kubectl get pods
kubectl port-forward [PODNAME] 8080:8080

minikube start --extra-config "apiserver.cors-allowed-origins=["http://boot.dev"]"

kubectl get pods -o wide

kubectl proxy

kubectl get deployment synergychat-web -o yaml
kubectl edit deployment synergychat-web
kubectl get replicasets
kubectl get pod
kubectl get pods -o wide
kubectl proxy
kubectl apply -f api-deployment.yaml
kubectl proxy
kubectl apply -f api-configmap.yaml
kubectl get configmaps

# pods can be destroyed
# Services forward requests to a group of pods
# Gateway api
kubectl get svc web-service -o yaml

minikube tunnel -c
minikube tunnel --bind-address="127.0.0.1" -c
```

Thrashing Pods

One of the most common problems you'll run into when working with Kubernetes is Pods that keep crashing and restarting. This is called "thrashing" and it's usually caused by one of a few things:

    The application recently had a bug introduced in the latest image version
    The application is misconfigured and can't start properly
    A dependency of the application is misconfigured and the application can't start properly
    The application is trying to use too much memory and is being killed by Kubernetes

What Is “CrashLoopBackoff”?

When a pod's status is CrashLoopBackoff, that means the container is crashing (the program is exiting with error code 1).

Because Kubernetes is all about building self-healing systems, it will automatically restart the container. However, each time it tries to restart the container, if it crashes again, it will wait longer and longer in between restarts. That's why it's called a "backoff".
