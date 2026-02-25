# Kubernetes Local Demo Guide

This repo contains sample Kubernetes manifests:
- `deployment.yml`
- `pod.yml`
- `deployment-vars.yml`

## Install kind 

https://kind.sigs.k8s.io/docs/user/quick-start/

## 1) Install `kubectl` and Minikube

### Windows
1. Install `kubectl`:
   - `winget install -e --id Kubernetes.kubectl`
2. Install Minikube:
   - `winget install -e --id Kubernetes.minikube`
3. Verify:
   - `kubectl version --client`
   - `minikube version`

Notes:
- You also need a container runtime/driver (Docker Desktop is most common on Windows).

### macOS
1. Install `kubectl`:
   - `brew install kubectl`
2. Install Minikube:
   - `brew install minikube`
3. Verify:
   - `kubectl version --client`
   - `minikube version`

### Ubuntu
1. Install `kubectl`:
   - `sudo apt-get update`
   - `sudo apt-get install -y kubectl`
2. Install Minikube:
   - `curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64`
   - `sudo install minikube-linux-amd64 /usr/local/bin/minikube`
3. Verify:
   - `kubectl version --client`
   - `minikube version`

## 2) Start local Kubernetes cluster

1. Start Minikube:
   - `minikube start`
2. Confirm context:
   - `kubectl config current-context`
3. Check nodes:
   - `kubectl get nodes`

## 3) Deploy manifests from this repo

Run from this folder (`kubernetes-training`):

- `kubectl apply -f deployment.yml`
- `kubectl apply -f pod.yml`
- `kubectl apply -f deployment-vars.yml` (optional, if you want this variant too)

You can also apply all YAML files at once:
- `kubectl apply -f .`

## 4) Useful demo commands (`kubectl get`, inspect, logs)

- `kubectl get all`
- `kubectl get pods -o wide`
- `kubectl get deployments`
- `kubectl get services`
- `kubectl get configmaps`
- `kubectl get secrets`

Inspect resource details:
- `kubectl describe deployment helloworld-deployment`
- `kubectl describe pod pod1`
- `kubectl describe service helloworld-service`

View logs:
- `kubectl logs deployment/helloworld-deployment`
- `kubectl logs pod/pod1`

## 5) Access service locally

If service type is `ClusterIP`, use port-forward:
- `kubectl port-forward service/helloworld-service 8080:80`

Then open:
- `http://localhost:8080`

## 6) Update and re-apply

After editing YAML files:
- `kubectl apply -f deployment.yml`
- `kubectl apply -f pod.yml`

Watch rollout:
- `kubectl rollout status deployment/helloworld-deployment`

## 7) Clean up (`kubectl delete`)

Delete specific files:
- `kubectl delete -f pod.yml`
- `kubectl delete -f deployment.yml`
- `kubectl delete -f deployment-vars.yml`

Or delete everything created from this folder:
- `kubectl delete -f .`

Stop Minikube when done:
- `minikube stop`

Delete the Minikube cluster completely:
- `minikube delete`

