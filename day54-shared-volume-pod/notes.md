# Notes – Day 54: Multi-Container Pod with Shared Volume

This document provides a detailed walkthrough of creating a multi-container pod where containers share data using an `emptyDir` volume.

## 📝 Pod Manifest

The following YAML manifest defines the `volume-share-devops` pod, which includes two containers and a shared `emptyDir` volume.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: volume-share-devops
spec:
  containers:
  - name: volume-container-devops-1
    image: fedora:latest
    command: ["/bin/sh", "-c", "sleep 10000"]
    volumeMounts:
    - name: volume-share
      mountPath: /tmp/blog
  - name: volume-container-devops-2
    image: fedora:latest
    command: ["/bin/sh", "-c", "sleep 10000"]
    volumeMounts:
    - name: volume-share
      mountPath: /tmp/demo
  volumes:
  - name: volume-share
    emptyDir: {}
```

## 🔍 Why `emptyDir`?

An `emptyDir` volume is created when a Pod is assigned to a Node, and exists as long as that Pod is running on that node. As the name says, it is initially empty.

- **Shared Storage:** Provides a temporary storage directory shared between all containers in a pod.
- **Lifecycle:** The data in an `emptyDir` volume is deleted when the pod is terminated. The volume's lifecycle is tied to the pod's lifecycle.
- **Use Cases:** Useful for temporary data sharing between containers, such as:
  - A sidecar container that generates configuration for the main application container.
  - A content generator container that fetches data and a web server container that serves the data.

## ✅ Commands Used

Here are the commands to create the pod, verify the shared volume, and clean up.

```bash
# Apply the pod manifest to create the pod
kubectl apply -f volume-share-devops.yaml

# Verify the pod is running
kubectl get pods

# Exec into the first container and create a file in the shared volume
kubectl exec -it volume-share-devops -c volume-container-devops-1 -- \
  bash -c "echo 'Hello from container 1' > /tmp/blog/blog.txt"

# Verify that the file is accessible from the second container
kubectl exec -it volume-share-devops -c volume-container-devops-2 -- \
  cat /tmp/demo/blog.txt

# Clean up the pod
kubectl delete pod volume-share-devops
```

## 💡 Key Takeaways

- `emptyDir` is the simplest way to share files between containers in the same pod.
- The mount paths for the shared volume can be different in each container.
- `emptyDir` is suitable for temporary data that does not need to be persisted beyond the pod's lifetime.