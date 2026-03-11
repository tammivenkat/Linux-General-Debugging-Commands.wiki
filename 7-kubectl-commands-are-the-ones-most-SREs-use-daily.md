### 1️⃣ kubectl get

The most frequently used command.

Shows cluster resources.

Example:
kubectl get pods

Common variations:

kubectl get pods -A
kubectl get nodes
kubectl get svc
kubectl get deployments

Useful option:

kubectl get pods -o wide

Shows:
node
pod IP
container image

Example output:

NAME      READY   STATUS    IP           NODE
nginx     1/1     Running   10.42.0.15   ubuntu-srelab
### 2️⃣ kubectl describe

Shows detailed information and events.

Example:

kubectl describe pod nginx

Important sections:

Containers
Events
Conditions
Volumes

Very useful for debugging:

CrashLoopBackOff
scheduling failures
image pull errors

### 3️⃣ kubectl logs

Used to read container logs.

Example:

kubectl logs nginx

Follow logs live:

kubectl logs -f nginx

If multiple containers:

kubectl logs nginx -c container-name

### 4️⃣ kubectl exec

Run commands inside a container.

Example:

kubectl exec -it nginx -- /bin/bash

Now you are inside the container.

Example debugging commands:

curl
ping
nslookup
ip a

This is essential for debugging network issues.

### 5️⃣ kubectl apply

Creates or updates resources from YAML.

Example:

kubectl apply -f deployment.yaml

Used for:

deployments
services
configmaps
ingress

It is idempotent, meaning it updates existing resources.

6️⃣ kubectl delete

Removes resources.

Example:

kubectl delete pod nginx

Delete from YAML:

kubectl delete -f deployment.yaml

Useful for cleanup during labs.

### 7️⃣ kubectl top

Shows resource usage.

Example:

kubectl top pods

Example output:

NAME     CPU(cores)   MEMORY(bytes)
nginx    5m           10Mi

Also:

kubectl top nodes

Requires Metrics Server, which your k3s cluster already installed.

### 🧠 Bonus: 3 Flags Every Engineer Uses
-A

All namespaces

kubectl get pods -A -o wide
kubectl get pods -o wide

Adds networking information.

-o yaml
kubectl get pod nginx -o yaml

Shows full object definition.

⚡ Example Real Debugging Flow

Example troubleshooting a failing pod:

kubectl get pods
kubectl describe pod nginx
kubectl logs nginx
kubectl exec -it nginx -- bash

This workflow solves most issues.

### 🚀 One More Very Powerful Command (Used in Interviews)
kubectl get all

Shows:

pods
services
deployments
replicasets

Very useful when exploring a namespace.