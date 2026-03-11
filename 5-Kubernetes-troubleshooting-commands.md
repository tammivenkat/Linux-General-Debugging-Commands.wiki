These 5 Kubernetes troubleshooting commands appear very frequently in DevOps / SRE interviews and also in real production debugging for Kubernetes clusters.

### 1️⃣ Check Cluster Health

First step in debugging: verify the cluster itself.

kubectl cluster-info

Example output:

Kubernetes control plane is running at https://127.0.0.1:6443
CoreDNS is running at https://127.0.0.1:6443/api/v1/namespaces/kube-system/services/kube-dns:dns/proxy

venkat@ubuntu-srelab:~$ kubectl cluster-info
Kubernetes control plane is running at https://127.0.0.1:6443
CoreDNS is running at https://127.0.0.1:6443/api/v1/namespaces/kube-system/services/kube-dns:dns/proxy
Metrics-server is running at https://127.0.0.1:6443/api/v1/namespaces/kube-system/services/https:metrics-server:https/proxy

To further debug and diagnose cluster problems, use 'kubectl cluster-info dump'.
venkat@ubuntu-srelab:~$

This confirms:

API server reachable
DNS service running

### 2️⃣ Check Node Health
kubectl get nodes

Example:

NAME            STATUS   ROLES           VERSION
ubuntu-srelab   Ready    control-plane   v1.34.4+k3s1

Important statuses:

Ready ✅

NotReady ❌

SchedulingDisabled

More details:

kubectl describe node ubuntu-srelab

venkat@ubuntu-srelab:~$ kubectl get nodes
NAME            STATUS   ROLES           AGE     VERSION
ubuntu-srelab   Ready    control-plane   6d23h   v1.34.4+k3s1
venkat@ubuntu-srelab:~$ kubectl describe node ubuntu-srelab
Name:               ubuntu-srelab
Roles:              control-plane
Labels:             beta.kubernetes.io/arch=amd64
                    beta.kubernetes.io/instance-type=k3s
                    beta.kubernetes.io/os=linux
                    kubernetes.io/arch=amd64
                    kubernetes.io/hostname=ubuntu-srelab
                    kubernetes.io/os=linux
                    node-role.kubernetes.io/control-plane=true
                    node.kubernetes.io/instance-type=k3s
Annotations:        alpha.kubernetes.io/provided-node-ip: 172.19.16.156
                    flannel.alpha.coreos.com/backend-data: {"VNI":1,"VtepMAC":"86:e6:99:46:f6:58"}
                    flannel.alpha.coreos.com/backend-type: vxlan
                    flannel.alpha.coreos.com/kube-subnet-manager: true
                    flannel.alpha.coreos.com/public-ip: 172.19.16.156
                    k3s.io/hostname: ubuntu-srelab
                    k3s.io/internal-ip: 172.19.16.156
                    k3s.io/node-args: ["server"]
                    k3s.io/node-config-hash: MLFMUCBMRVINLJJKSG32TOUFWB4CN55GMSNY25AZPESQXZCYRN2A====
                    k3s.io/node-env: {}
                    node.alpha.kubernetes.io/ttl: 0
                    volumes.kubernetes.io/controller-managed-attach-detach: true
CreationTimestamp:  Wed, 04 Mar 2026 18:34:24 +0530
Taints:             <none>
Unschedulable:      false
Lease:
  HolderIdentity:  ubuntu-srelab
  AcquireTime:     <unset>
  RenewTime:       Wed, 11 Mar 2026 17:57:55 +0530
Conditions:
  Type             Status  LastHeartbeatTime                 LastTransitionTime                Reason                       Message
  ----             ------  -----------------                 ------------------                ------                       -------
  MemoryPressure   False   Wed, 11 Mar 2026 17:57:13 +0530   Wed, 04 Mar 2026 18:34:24 +0530   KubeletHasSufficientMemory   kubelet has sufficient memory available
  DiskPressure     False   Wed, 11 Mar 2026 17:57:13 +0530   Wed, 04 Mar 2026 18:34:24 +0530   KubeletHasNoDiskPressure     kubelet has no disk pressure
  PIDPressure      False   Wed, 11 Mar 2026 17:57:13 +0530   Wed, 04 Mar 2026 18:34:24 +0530   KubeletHasSufficientPID      kubelet has sufficient PID available
  Ready            True    Wed, 11 Mar 2026 17:57:13 +0530   Wed, 04 Mar 2026 18:34:24 +0530   KubeletReady                 kubelet is posting ready status
Addresses:
  InternalIP:  172.19.16.156
  Hostname:    ubuntu-srelab
Capacity:
  cpu:                2
  ephemeral-storage:  30290432Ki
  hugepages-1Gi:      0
  hugepages-2Mi:      0
  memory:             1950592Ki
  pods:               110
Allocatable:
  cpu:                2
  ephemeral-storage:  29466532227
  hugepages-1Gi:      0
  hugepages-2Mi:      0
  memory:             1950592Ki
  pods:               110
System Info:
  Machine ID:                 8c9d25390ef34d2cb4f3059e7c2c949f
  System UUID:                8fc2ded2-d9b3-4d88-b6d3-90fe23e0c737
  Boot ID:                    2e4767ec-daa9-408f-8a1c-5a064e315eab
  Kernel Version:             6.8.0-1044-azure
  OS Image:                   Ubuntu 22.04.5 LTS
  Operating System:           linux
  Architecture:               amd64
  Container Runtime Version:  containerd://2.1.5-k3s1
  Kubelet Version:            v1.34.4+k3s1
  Kube-Proxy Version:
PodCIDR:                      10.42.0.0/24
PodCIDRs:                     10.42.0.0/24
ProviderID:                   k3s://ubuntu-srelab
Non-terminated Pods:          (6 in total)
  Namespace                   Name                                       CPU Requests  CPU Limits  Memory Requests  Memory Limits  Age
  ---------                   ----                                       ------------  ----------  ---------------  -------------  ---
  default                     nginx                                      0 (0%)        0 (0%)      0 (0%)           0 (0%)         6m33s
  kube-system                 coredns-695cbbfcb9-mm9nf                   100m (5%)     0 (0%)      70Mi (3%)        170Mi (8%)     6d23h
  kube-system                 local-path-provisioner-546dfc6456-nr74b    0 (0%)        0 (0%)      0 (0%)           0 (0%)         6d23h
  kube-system                 metrics-server-c8774f4f4-4x2th             100m (5%)     0 (0%)      70Mi (3%)        0 (0%)         6d23h
  kube-system                 svclb-traefik-b1cc2035-774qs               0 (0%)        0 (0%)      0 (0%)           0 (0%)         6d23h
  kube-system                 traefik-55db578d67-qtkct                   0 (0%)        0 (0%)      0 (0%)           0 (0%)         6d23h
Allocated resources:
  (Total limits may be over 100 percent, i.e., overcommitted.)
  Resource           Requests    Limits
  --------           --------    ------
  cpu                200m (10%)  0 (0%)
  memory             140Mi (7%)  170Mi (8%)
  ephemeral-storage  0 (0%)      0 (0%)
  hugepages-1Gi      0 (0%)      0 (0%)
  hugepages-2Mi      0 (0%)      0 (0%)
Events:              <none>
venkat@ubuntu-srelab:~$

Look at:

conditions
memory pressure
disk pressure

### 3️⃣ Identify Failing Pods
kubectl get pods -A

Example:

NAMESPACE     NAME                     STATUS
default       nginx                    Running
kube-system   coredns-abc123           Running

Look for:

CrashLoopBackOff
ImagePullBackOff
Pending
Error

### 4️⃣ Investigate Pod Failure

When a pod fails:

kubectl describe pod <pod-name>

Example:

kubectl describe pod nginx

Check the Events section:

FailedScheduling
FailedMount
Back-off restarting container

This usually reveals the problem.

5️⃣ Check Application Logs
kubectl logs <pod-name>

Example:

kubectl logs nginx

For live logs:

kubectl logs -f nginx

If multiple containers:

kubectl logs nginx -c container-name
### 🧠 The Classic Interview Debugging Workflow

Interviewers often expect this exact flow:

kubectl get nodes
kubectl get pods -A
kubectl describe pod <pod>
kubectl logs <pod>
kubectl exec -it <pod> -- bash

This demonstrates systematic debugging.

### ⚡ Example Scenario (Very Common Interview Question)

Question:
"Your pod is in CrashLoopBackOff. What do you do?"

Answer workflow:

kubectl get pods
kubectl describe pod <pod>
kubectl logs <pod>
kubectl exec -it <pod> -- bash
kubectl get events

### 🚀 One Extremely Powerful Command (Senior Engineers Use This)
kubectl get pods -A -o wide

This shows:

node location
pod IP
container image

Example:

NAME     READY   STATUS    IP           NODE
nginx    1/1     Running   10.42.0.15   ubuntu-srelab

This helps debug networking issues quickly.