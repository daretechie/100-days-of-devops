# Notes – Day 56: Nginx Deployment with NodePort Service

This document details how to create a scalable and highly available Nginx web server using a Kubernetes Deployment and expose it externally with a NodePort Service.

## 📝 Kubernetes Manifests

We use two separate manifests: one for the Deployment to manage the Pods, and one for the Service to expose them.

### 1. `nginx-deployment.yaml`

This manifest creates a Deployment that ensures three replicas of the Nginx pod are always running.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  # 1. Desired number of replicas
  replicas: 3
  # 2. Selector to link this Deployment to its Pods
  selector:
    matchLabels:
      app: nginx
  # 3. Pod template for creating new Pods
  template:
    metadata:
      labels:
        app: nginx # Must match the selector
    spec:
      containers:
        - name: nginx-container
          image: nginx:latest
          ports:
            - containerPort: 80
```

### 2. `nginx-service.yaml`

This manifest creates a NodePort service to expose the Nginx pods to external traffic on a static port on each node.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  # 1. Expose the service on a static port on each node
  type: NodePort
  # 2. Select the Pods to forward traffic to
  selector:
    app: nginx # Must match the labels on the Pods
  ports:
    # 3. Port mapping configuration
    - port: 80 # Port on the service itself
      targetPort: 80 # Port on the Pods
      nodePort: 30011 # Static port on the cluster nodes
```

## 🔍 Kubernetes Concepts

### Deployment
A **Deployment** is a Kubernetes object that manages a set of identical Pods. It provides declarative updates to Pods along with many other features:
- **Scalability:** Easily scale the number of replicas up or down.
- **Self-healing:** If a Pod crashes, the Deployment Controller replaces it automatically.
- **Rolling Updates:** Update the application with zero downtime by incrementally updating Pods.

### NodePort Service
A **Service** exposes an application running on a set of Pods as a network service. `NodePort` is a type of service that:
- Exposes the service on a specific port on each of the cluster's nodes.
- Allows you to access the service from outside the cluster at `<NodeIP>:<NodePort>`.
- Is great for development and testing environments.

## ✅ Verification Commands

Use these commands to deploy and verify the Nginx application.

```bash
# 1. Apply both manifests to create the Deployment and Service
kubectl apply -f nginx-deployment.yaml
kubectl apply -f nginx-service.yaml

# 2. Verify that the Deployment, Service, and Pods are created
# You should see 1 Deployment, 1 Service, and 3 running Pods.
kubectl get deployment,service,pods

# 3. Get the IP address of one of your cluster nodes
# (Replace <node-name> with an actual node name from 'kubectl get nodes')
kubectl get node <node-name> -o wide

# 4. Access the Nginx welcome page from outside the cluster
# (Replace <Node-IP> with the IP from the previous command)
curl http://<Node-IP>:30011

# 5. Clean up the resources when finished
kubectl delete deployment nginx-deployment
kubectl delete service nginx-service
```

## 💡 Key Takeaways

- **Deployments** are the standard for running stateless applications on Kubernetes, providing scalability and resilience.
- **Services** provide a stable endpoint (IP address and DNS name) for accessing a set of Pods, decoupling the frontend from the backend Pods.
- The `selector` field is the critical link that connects a Service to a set of Pods (via their labels) and a Deployment to its Pods.