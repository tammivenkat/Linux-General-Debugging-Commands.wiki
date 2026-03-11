Understanding this single flow makes Kubernetes networking much easier.

We will visualize the path inside your K3s cluster running Kubernetes.

🧭 The Complete Kubernetes Networking Path

When a pod calls a service, traffic flows like this:

Pod → Service IP → kube-proxy → iptables → Pod

Example from your cluster:

10.42.0.12  → 10.43.55.20 → kube-proxy → iptables → 10.42.0.10
(Client)      (Service)                      (Backend Pod)

Where:

10.42.x.x = Pod network

10.43.x.x = Service network

1️⃣ Step 1 — Identify Pod IP

Run:

kubectl get pods -o wide

Example:

venkat@ubuntu-srelab:~$ kubectl get pods -o wide
NAME      READY   STATUS    RESTARTS   AGE     IP           NODE            NOMINATED NODE   READINESS GATES
nginx     1/1     Running   0          5h53m   10.42.0.19   ubuntu-srelab   <none>           <none>
nginx-1   1/1     Running   0          32m     10.42.0.20   ubuntu-srelab   <none>           <none>
pod1      1/1     Running   0          17m     10.42.0.22   ubuntu-srelab   <none>           <none>
pod2      1/1     Running   0          17m     10.42.0.23   ubuntu-srelab   <none>           <none>
venkat@ubuntu-srelab:~$


So:

Client Pod IP = 10.42.0.12
Server Pod IP = 10.42.0.10
2️⃣ Step 2 — Identify Service IP

Run:

kubectl get svc

Example:

NAME     TYPE        CLUSTER-IP     PORT
nginx    ClusterIP   10.43.55.20    80

So the client pod sends traffic to:

http://10.43.55.20
3️⃣ Step 3 — Check Service Endpoints

Run:

kubectl get endpoints nginx

Example:

NAME    ENDPOINTS
nginx   10.42.0.10:80

This tells Kubernetes:

Service IP → Pod IP
10.43.55.20 → 10.42.0.10
4️⃣ Step 4 — See kube-proxy Rules

Service routing is implemented by kube-proxy using Linux iptables.

Check rules:

sudo iptables -t nat -L -n | grep 10.43

Example:

KUBE-SVC-XXXXX  tcp  --  0.0.0.0/0  10.43.55.20  tcp dpt:80

This rule says:

Traffic to Service IP → send to backend pod
5️⃣ Step 5 — Watch the Traffic Flow

If client pod runs:

curl nginx

Actual flow becomes:

Client Pod (10.42.0.12)
        │
        ▼
Service IP (10.43.55.20)
        │
        ▼
kube-proxy
        │
        ▼
iptables NAT rule
        │
        ▼
Backend Pod (10.42.0.10)

Response comes back the same path.

🧠 Visual Diagram (Simple)
+-------------+
| Client Pod  |
|10.42.0.12   |
+-------------+
       |
       v
+-------------+
| Service IP  |
|10.43.55.20  |
+-------------+
       |
       v
+-------------+
| kube-proxy  |
| iptables    |
+-------------+
       |
       v
+-------------+
| nginx Pod   |
|10.42.0.10   |
+-------------+
🚀 The 30-Second Networking Debug Method

When debugging networking:

kubectl get pods -o wide
kubectl get svc
kubectl get endpoints
sudo iptables -t nat -L -n | grep KUBE
kubectl exec -it <pod> -- curl <service>

This reveals every step of the networking path.

⚡ One Interesting Thing in Your K3s Cluster

Because you installed K3s, networking is provided by:

Flannel CNI

Flannel creates:

cni0
flannel.1

You can verify:

ip a

You should see something like:

cni0
flannel.1

These interfaces handle pod-to-pod overlay networking.