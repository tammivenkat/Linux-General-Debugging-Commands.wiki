These 6 advanced kubectl commands are the ones senior SREs use to debug clusters very quickly. They go beyond the basic commands and are extremely useful when troubleshooting Kubernetes environments.

### 1️⃣ kubectl get events

Shows what is happening in the cluster.

kubectl get events

Better version (sorted by time):

kubectl get events --sort-by=.metadata.creationTimestamp

Typical output:

Scheduled
Pulled image
Created container
Started container

This helps detect issues like:

image pull failures

scheduling problems

resource limits

### 2️⃣ kubectl get pods --field-selector

Filter resources using Kubernetes fields.

Example: show only pods on a specific node.

kubectl get pods --field-selector spec.nodeName=ubuntu-srelab

Example: show only running pods.

kubectl get pods --field-selector=status.phase=Running

This is extremely useful in large clusters.

### 3️⃣ kubectl port-forward

Expose a pod locally without creating a service.

Example:

kubectl port-forward pod/nginx 8080:80

Now access locally:

http://localhost:8080

Very useful when debugging applications.

### 4️⃣ kubectl get pods -o jsonpath

Extract specific data.

Example: get pod IP addresses.

kubectl get pods -o jsonpath='{.items[*].status.podIP}'

Example: get pod names.

kubectl get pods -o jsonpath='{.items[*].metadata.name}'

This is commonly used in automation scripts.

### 5️⃣ kubectl api-resources

Shows all resource types supported by the cluster.

kubectl api-resources

Example output:

pods
services
deployments
configmaps
secrets

This helps you discover what resources exist.

### 6️⃣ kubectl explain

Shows documentation for Kubernetes objects.

Example:

kubectl explain pod

Example:

kubectl explain deployment.spec

This is extremely useful when writing YAML.

🧠 Real Production Debugging Example

Suppose an application is failing.

### An SRE might run:

kubectl get pods -A
kubectl describe pod <pod>
kubectl logs <pod>
kubectl get events --sort-by=.metadata.creationTimestamp
kubectl port-forward pod/<pod> 8080:80
kubectl exec -it <pod> -- bash

This workflow solves most issues quickly.

### 🚀 Small Exercise in Your Lab

Try this:

kubectl run nginx --image=nginx

Then run:

kubectl get events --sort-by=.metadata.creationTimestamp

You will see the entire lifecycle of the pod creation.