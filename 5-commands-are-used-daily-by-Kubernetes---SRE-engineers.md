These 5 commands are used daily by Kubernetes / SRE engineers because they let you debug things faster than using kubectl alone. I’ll keep them practical so you can immediately try them in your k3s lab.

We’ll cover:

watch
xargs
jq
ss
nsenter

1️⃣ watch — Monitor changes in real time

From procps-ng.

Instead of running a command repeatedly, watch executes it every few seconds.

Example:

watch kubectl get pods

Output refreshes every 2 seconds.

Very useful for:

watch kubectl get pods -A

You can observe:

pod creation

CrashLoopBackOff

scaling events

Example during deployments:

watch kubectl get deployment
2️⃣ xargs — Pass output as arguments

From GNU coreutils.

It lets you take output from one command and use it as input for another.

Example: delete multiple pods.

Without xargs:

kubectl delete pod pod1 pod2 pod3

With xargs:

kubectl get pods | grep nginx | awk '{print $1}' | xargs kubectl delete pod

Workflow:

kubectl get pods
        ↓
grep nginx
        ↓
awk extract pod name
        ↓
xargs delete pods

Very powerful in scripting.

3️⃣ jq — Parse JSON output

From jq.

Kubernetes outputs a lot of JSON.

Install if needed:

sudo apt install jq

Example:

kubectl get pods -o json | jq '.items[].metadata.name'

Output:

coredns-xxxxx
metrics-server-xxxxx
traefik-xxxxx

Example: extract pod IPs

kubectl get pods -A -o json | jq '.items[].status.podIP'

Example: get node names

kubectl get nodes -o json | jq '.items[].metadata.name'

This is extremely useful for automation.

4️⃣ ss — Inspect network sockets

From iproute2.

This replaces netstat.

Example:

ss -lntp

Shows:

listening ports
process using the port

Example: check Kubernetes API server

sudo ss -lntp | grep 6443

You should see:

k3s listening on port 6443

Useful for debugging:

API server

ingress

services

node ports

5️⃣ nsenter — Enter container namespaces

From util-linux.

This is a very powerful debugging tool.

It lets you enter:

container network

container process

container mount namespace

Example workflow:

Find container process:

ps aux | grep nginx

Then enter its network namespace:

sudo nsenter -t <PID> -n

Now you are inside the container network stack.

You can run:

ip a
route

This helps debug:

pod networking

DNS issues

CNI problems

🧠 Why These 5 Tools Matter

Kubernetes troubleshooting often requires Linux-level debugging.

Example real debugging flow:

kubectl get pods
        ↓
watch deployment status
        ↓
ss check listening ports
        ↓
jq extract JSON fields
        ↓
nsenter inspect container network
🚀 Quick Lab for Your Cluster

Try these:

watch kubectl get pods -A

Open another terminal:

kubectl run nginx --image=nginx

You’ll see the pod lifecycle live.