# Notes – Day 55: Sidecar Logging Pattern

This document explains the implementation of the sidecar logging pattern in Kubernetes, using a shared volume between an Nginx web server and a logging container.

## 📝 Pod Manifest: `webserver-pod.yaml`

The following manifest defines the `webserver` pod. It consists of an Nginx container and a sidecar container that share a volume for logging.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: webserver
spec:
  volumes:
    # 1. Define a shared emptyDir volume
    - name: shared-logs
      emptyDir: {}

  containers:
    # 2. Main application container (Nginx)
    - name: nginx-container
      image: nginx:latest
      volumeMounts:
        # 3. Mount the shared volume to Nginx's log directory
        - name: shared-logs
          mountPath: /var/log/nginx

    # 4. Sidecar container for log processing
    - name: sidecar-container
      image: ubuntu:latest
      # 5. Continuously read logs from the shared volume
      command:
        [
          "sh",
          "-c",
          "while true; do cat /var/log/nginx/access.log /var/log/nginx/error.log; sleep 30; done",
        ]
      volumeMounts:
        # 6. Mount the same shared volume
        - name: shared-logs
          mountPath: /var/log/nginx
```

## 🔍 The Sidecar Pattern

The sidecar pattern involves co-locating a secondary container with the main application container in the same pod. They share resources like volumes and networking. This promotes **separation of concerns**.

**Benefits for Logging:**

- **Decoupling:** The main container's only job is to run the application (Nginx). It simply writes logs to its standard location, unaware of the logging mechanism.
- **Modularity:** The sidecar container's only job is to handle logs (e.g., read, process, or forward them). This container can be updated or replaced independently of the main application.
- **Efficiency:** Both containers share the same `emptyDir` volume, providing a simple and efficient way to access logs without any network overhead.

## ✅ Verification Commands

Use these commands to deploy the pod and observe the sidecar logging in action.

```bash
# 1. Apply the pod manifest
kubectl apply -f webserver-pod.yaml

# 2. Verify the pod is running with both containers
kubectl get pod webserver

# 3. Stream the logs from the sidecar container in a separate terminal
# This will show the output of the 'cat' command every 30 seconds.
kubectl logs -f webserver -c sidecar-container

# 4. Generate some access logs by sending requests to the Nginx server.
# Exec into the pod and use curl to make a request to the Nginx server.
kubectl exec -it webserver -c nginx-container -- bash -c "apt-get update && apt-get install -y curl && curl localhost"

# 5. Observe the new access logs appearing in the sidecar's output.

# 6. Clean up the pod when finished
kubectl delete pod webserver
```

## 💡 Key Takeaways

- The sidecar pattern is a powerful way to extend and enhance the functionality of an existing container without modifying it.
- `emptyDir` volumes are a perfect fit for sharing temporary data, like logs, between containers within the same pod.
- This pattern is widely used for more than just logging, including monitoring, service discovery, and as a core component of service meshes like Istio.