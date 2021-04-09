**k3s**

https://k3s.io/

https://serverfault.com/questions/1029476/can-i-run-a-single-node-k3s-cluster

Lightweight Kubernetes. Easy to install, half the memory, all in a binary less than 100 MB.
- Packaged as a single binary
- Operation of all Kubernetes control plane complonents is encapsulated in a single binary and process. This allows K3s to automate and manage complex cluster operations like distributing certificates 

Installing - `curl -sfL https://get.k3s.io | sh -`

Get nodes - `k3s kubectl get node`

**kubespray**

https://github.com/kubernetes-sigs/kubespray

**kubeadm**

Good for a single node cluster?

https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/create-cluster-kubeadm/

**minikube**

https://minikube.sigs.k8s.io/docs/start/

`minikube start`

`kubectl get pods`