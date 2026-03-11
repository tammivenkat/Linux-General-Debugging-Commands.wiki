### 1️⃣ Check Pod IP Addresses

First confirm that pods received IPs.

kubectl get pods -o wide

Example:
venkat@ubuntu-srelab:~$ kubectl get pods -o wide
NAME    READY   STATUS    RESTARTS   AGE     IP           NODE            NOMINATED NODE   READINESS GATES
nginx   1/1     Running   0          5h14m   10.42.0.19   ubuntu-srelab   <none>           <none>
venkat@ubuntu-srelab:~$

Things to verify:

Pod has an IP
Node name
Pod status is Running

If IP is missing, the CNI plugin may be broken.

### 2️⃣ Check Service Networking

List services:

kubectl get svc

Example:
venkat@ubuntu-srelab:~$ kubectl run nginx-1 --image=nginx
pod/nginx-1 created
venkat@ubuntu-srelab:~$ kubectl get pods -o wide
NAME      READY   STATUS    RESTARTS   AGE     IP           NODE            NOMINATED NODE   READINESS GATES
nginx     1/1     Running   0          5h21m   10.42.0.19   ubuntu-srelab   <none>           <none>
nginx-1   1/1     Running   0          19s     10.42.0.20   ubuntu-srelab   <none>           <none>
venkat@ubuntu-srelab:~$ kubectl expose pod nginx-1 --port=80 --target-port=80 --type=ClusterIP
service/nginx-1 exposed
venkat@ubuntu-srelab:~$ kubectl get svc
NAME         TYPE        CLUSTER-IP    EXTERNAL-IP   PORT(S)   AGE
kubernetes   ClusterIP   10.43.0.1     <none>        443/TCP   7d4h
nginx-1      ClusterIP   10.43.1.162   <none>        80/TCP    22s
venkat@ubuntu-srelab:~$


Important fields:
CLUSTER-IP
PORT

These are internal load balancer IPs.

### 3️⃣ Verify DNS Resolution

DNS failures are extremely common.

Check DNS pods:

kubectl get pods -n kube-system

Look for:

coredns

CoreDNS provides cluster DNS.

Entity reference:
CoreDNS

Example test:

kubectl run dns-test --image=busybox -it --rm -- sh

Inside container run:

nslookup kubernetes.default

Expected output:
venkat@ubuntu-srelab:~$ kubectl run dns-test --image=busybox -it --rm -- sh
All commands and output from this session will be recorded in container logs, including credentials and sensitive information passed through the command prompt.
If you don't see a command prompt, try pressing enter.
/ # nslookup kubernetes.default
Server:         10.43.0.10
Address:        10.43.0.10:53

** server can't find kubernetes.default: NXDOMAIN

** server can't find kubernetes.default: NXDOMAIN

/ #

10.43.0.10 kubernetes.default.svc.cluster.local


### 4️⃣ Test Pod-to-Pod Connectivity

Inside a pod:

kubectl exec -it nginx -- sh

Then test network:

ping <pod-ip>

Example:

ping 10.42.0.15

If ping fails:

CNI issue
firewall rules
network policy

### 5️⃣ Check Node Networking

Check node routes:

ip route

You should see something like:

venkat@ubuntu-srelab:~$ ip route
default via 172.19.16.1 dev eth0 proto dhcp metric 100
10.42.0.0/24 dev cni0 proto kernel scope link src 10.42.0.1
169.254.0.0/16 dev eth0 scope link metric 1000
172.19.16.0/20 dev eth0 proto kernel scope link src 172.19.16.156 metric 100
venkat@ubuntu-srelab:~$

podCIDR: 10.42.0.0/24

This means pod network CIDR is working.

🧠 Networking Architecture in Your K3s Lab

Your cluster networking probably looks like this:

Node network:      192.168.x.x
Pod network:       10.42.0.0/16
Service network:   10.43.0.0/16

Flow example:

Pod → Service → Pod
Pod → DNS → Service
Pod → Internet
🚀 Small Lab (Very Useful for Interviews)

Create two pods:

kubectl run pod1 --image=busybox -- sleep 3600
kubectl run pod2 --image=busybox -- sleep 3600

Get IPs:

kubectl get pods -o wide

Then test connectivity:

kubectl exec -it pod1 -- ping <pod2-ip>

This proves pod networking works.

⚡ Important Thing You Observed Earlier

You asked earlier why you couldn't see:

kube-apiserver
kube-controller-manager
kube-scheduler
etcd

That is because K3s runs them as a single binary process, unlike **Kubernetes installed via kubeadm.

So the process appears as:

/usr/local/bin/k3s server

Internally it runs:

kube-apiserver
kube-controller-manager
kube-scheduler
embedded etcd / sqlite

