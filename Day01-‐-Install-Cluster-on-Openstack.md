使用 Vmware 平台，建至 Kubernetes Cluster。1 個 master，3 個 node。
|Role|IP| CPU| Memory|
|---|---|---|---|
|master|172.16.10.154| 2 vCPU|2 GB|
|node|172.16.10.218| 2 vCPU|2 GB|
|node|172.16.10.171| 2 vCPU|4 GB|
|node|172.16.10.100| 4 vCPU|4 GB|

## Step 1: Install Kubernetes Servers
```bash
sudo apt update && sudo apt -y full-upgrade
```
## Step 2: Install kubelet, kubeadm and kubectl

```bash
sudo apt install curl apt-transport-https -y
curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo gpg --dearmour -o /etc/apt/trusted.gpg.d/cgoogle.gpg
sudo tee /etc/apt/sources.list.d/kubernetes.list<<EOF
deb http://apt.kubernetes.io/ kubernetes-xenial main
# deb-src http://apt.kubernetes.io/ kubernetes-xenial main
EOF
sudo apt update
sudo apt -y install vim git curl wget kubelet=1.28.0-00 kubeadm=1.28.0-00 kubectl=1.28.0-00
sudo apt-mark hold kubelet kubeadm kubectl
```

```bash
$ kubectl version --client && kubeadm version
WARNING: This version information is deprecated and will be replaced with the output from kubectl version --short.  Use --output=yaml|json to get the full version.
Client Version: version.Info{Major:"1", Minor:"27", GitVersion:"v1.27.0", GitCommit:"1b4df30b3cdfeaba6024e81e559a6cd09a089d65", GitTreeState:"clean", BuildDate:"2023-04-11T17:10:18Z", GoVersion:"go1.20.3", Compiler:"gc", Platform:"linux/amd64"}
Kustomize Version: v5.0.1
kubeadm version: &version.Info{Major:"1", Minor:"27", GitVersion:"v1.27.0", GitCommit:"1b4df30b3cdfeaba6024e81e559a6cd09a089d65", GitTreeState:"clean", BuildDate:"2023-04-11T17:09:06Z", GoVersion:"go1.20.3", Compiler:"gc", Platform:"linux/amd64"}
```

Enable kernel modules and configure sysctl.

```bash
# Enable kernel modules
sudo modprobe overlay
sudo modprobe br_netfilter

# Add some settings to sysctl
sudo tee /etc/sysctl.d/kubernetes.conf<<EOF
net.bridge.bridge-nf-call-ip6tables = 1
net.bridge.bridge-nf-call-iptables = 1
net.ipv4.ip_forward = 1
EOF

# Reload sysctl
sudo sysctl --system
```


## Step 4: Install Container runtime (CRI-O)
```bash=
# Ensure you load modules
sudo modprobe overlay
sudo modprobe br_netfilter

# Set up required sysctl params
sudo tee /etc/sysctl.d/kubernetes.conf<<EOF
net.bridge.bridge-nf-call-ip6tables = 1
net.bridge.bridge-nf-call-iptables = 1
net.ipv4.ip_forward = 1
EOF

# Reload sysctl
sudo sysctl --system
```
```bash=
# Add CRI-O Repo
sudo su -
root@master:~# lsb_release -a
No LSB modules are available.
Distributor ID: Ubuntu
Description:    Ubuntu 22.04.3 LTS
Release:        22.04
Codename:       jammy

$ export OS=xUbuntu_22.04
$ export VERSION=1.28
$ echo "deb https://download.opensuse.org/repositories/devel:/kubic:/libcontainers:/stable/$OS/ /" > /etc/apt/sources.list.d/devel:kubic:libcontainers:stable.list
$ echo "deb http://download.opensuse.org/repositories/devel:/kubic:/libcontainers:/stable:/cri-o:/$VERSION/$OS/ /" > /etc/apt/sources.list.d/devel:kubic:libcontainers:stable:cri-o:$VERSION.list
$ curl -L https://download.opensuse.org/repositories/devel:kubic:libcontainers:stable:cri-o:$VERSION/$OS/Release.key | apt-key add -
$ curl -L https://download.opensuse.org/repositories/devel:/kubic:/libcontainers:/stable/$OS/Release.key | apt-key add -
```

```bash
# Install CRI-O
$ sudo apt update
$ sudo apt install cri-o cri-o-runc -y
```

```bash
# Start and enable Service
$ sudo systemctl daemon-reload
$ sudo systemctl restart crio
$ sudo systemctl enable crio
$ sudo systemctl status crio
```

每個節點，進行以下變更，讓節點的 IP 都是匹配每個主機的 IP，node01 就配置 node01 的 IP
```bash
$ echo "Environment=\"KUBELET_EXTRA_ARGS=--node-ip=172.16.10.154\"" | sudo tee -a /etc/systemd/system/kubelet.service.d/10-kubeadm.conf
$ sudo systemctl daemon-reload
```

上述的步驟都是每個節點都要。


## Step 5: Initialize master node

```bash
# Ensure br_netfilter module is loaded
lsmod | grep br_netfilter
br_netfilter           32768  0
bridge                307200  1 br_netfilter
```

```bash
sudo systemctl enable kubelet
```


```bash
# Pull container images
sudo kubeadm config images pull --cri-socket unix:///var/run/crio/crio.sock
```
初始化配置
```bash
# ref. https://kubernetes.io/docs/reference/config-api/kubeadm-config.v1beta3/
kubeadm config print init-defaults > kubead-config.yaml
vim kubead-config.yaml
apiVersion: kubeadm.k8s.io/v1beta3
bootstrapTokens:
- groups:
  - system:bootstrappers:kubeadm:default-node-token
  token: abcdef.0123456789abcdef
  ttl: 24h0m0s
  usages:
  - signing
  - authentication
kind: InitConfiguration
localAPIEndpoint:
  advertiseAddress: 172.16.10.154
  bindPort: 6443
nodeRegistration:
  criSocket: unix:///var/run/crio/crio.sock
  imagePullPolicy: IfNotPresent
  name: master
  taints: null
  kubeletExtraArgs:
    cloud-provider: "external"
skipPhases:
  - addon/kube-proxy
---
apiServer:
  timeoutForControlPlane: 4m0s
  extraArgs:
    cloud-provider: "external"
  certSANs:
    - xxx.xxx.xxx.xxx
apiVersion: kubeadm.k8s.io/v1beta3
certificatesDir: /etc/kubernetes/pki
clusterName: kubernetes
controllerManager:
  extraArgs:
    cloud-provider: "external"
dns: {}
etcd:
  local:
    dataDir: /var/lib/etcd
imageRepository: registry.k8s.io
kind: ClusterConfiguration
kubernetesVersion: 1.28.0
networking:
  dnsDomain: cluster.local
  serviceSubnet: 10.96.0.0/12
  podSubnet: 192.168.0.0/16
scheduler: {}
```

```bash
kubeadm init --config kubead-config.yaml
```

```bash
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config  
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

在做 `init` 時最後會給予期限限制的 token，該 token 是用來 Join 其它節點。類似如下:

```bash
# Join Token
kubeadm join 172.16.10.154:6443 --token ov3rtc.6h4lqlu0085f9khv \
        --discovery-token-ca-cert-hash sha256:05a9339eaa309f8507fac4aacc3ae0612c9e1d24d822e41377463364bd4b8c4b
```

## Step 6: Install Cilium CNI 

在 master 節點執行以下

安裝 Helm
```bash
# Install Helm
curl https://baltocdn.com/helm/signing.asc | gpg --dearmor | sudo tee /usr/share/keyrings/helm.gpg > /dev/null
sudo apt-get install apt-transport-https --yes
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/helm.gpg] https://baltocdn.com/helm/stable/debian/ all main" | sudo tee /etc/apt/sources.list.d/helm-stable-debian.list
sudo apt-get update
sudo apt-get install helm
```

透過 helm 安裝 cilium
```bash
helm repo add cilium https://helm.cilium.io/
helm install cilium cilium/cilium --version 1.15.1 --namespace kube-system --set kubeProxyReplacement=strict --set k8sServiceHost=172.16.10.154 --set ingressController.enabled=true --set ingressController.loadbalancerMode=shared --set k8sServicePort=6443 --set hubble.relay.enabled=true --set hubble.ui.enabled=true --set gatewayAPI.enabled=true
```

其中 `ingressController.enabled` 要用於實作 `Ingress` 用。更多配置細節可參考[官方](https://docs.cilium.io/en/stable/network/servicemesh/ingress/#installation)。


Ingress [配置](https://docs.cilium.io/en/latest/network/servicemesh/ingress/)

```bash
For shared load balancer mode
kubectl get services -n kube-system cilium-ingress
NAME             TYPE           CLUSTER-IP       EXTERNAL-IP       PORT(S)                      AGE
cilium-ingress   LoadBalancer   10.109.149.203   xxx.xxx.xxx.xxx   80:30255/TCP,443:32034/TCP   78d
```

## Gateway api

```bash
$ kubectl apply -f https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.1.0/standard-install.yaml
customresourcedefinition.apiextensions.k8s.io/gatewayclasses.gateway.networking.k8s.io created
customresourcedefinition.apiextensions.k8s.io/gateways.gateway.networking.k8s.io created
customresourcedefinition.apiextensions.k8s.io/grpcroutes.gateway.networking.k8s.io created
customresourcedefinition.apiextensions.k8s.io/httproutes.gateway.networking.k8s.io created
customresourcedefinition.apiextensions.k8s.io/referencegrants.gateway.networking.k8s.io created
```