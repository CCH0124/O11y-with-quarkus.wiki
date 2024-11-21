## Install cloud-provider-openstack
目的是為了整合 Openstack 的 Loadbalancer。

```bash
helm repo add cpo https://kubernetes.github.io/cloud-provider-openstack
helm repo update
```
準備 `openstack-ccm.yaml`。
`openstack-ccm.yaml` 配置可參考官方[連結](https://github.com/kubernetes/cloud-provider-openstack/blob/master/docs/openstack-cloud-controller-manager/using-openstack-cloud-controller-manager.md#config-openstack-cloud-controller-manager)。

本環境是配製如下：
```yaml
$ cat openstack-ccm.yaml
cloudConfig:
  global:
    auth-url: "https://openstack.cloudnative.tw:5000"
    application-credential-id: "xxxx"
    application-credential-name: "xxxx"
    application-credential-secret: "xxx"
    domain-id: "default"
    region: "RegionOne"
  loadBalancer:
    floating-network-id: "7d304522-1456-4aef-b953-c9775e3064f6"
    floating-subnet-id: "346c6134-c0fd-46ee-9e15-7ddcc9ce18d6"
    lb-provider: ovn
    lb-method: SOURCE_IP_PORT
```

檔案中 `application-credential` 可從平台 `identity/application credentials` 頁籤建立一個 `application credentials`。設定完後檔案下載內容會如下，內容會有可對應至 `openstack-ccm.yaml` 的欄位。而該 `cloud provider`　需要有 `load-balancer_member` 權限才能透過 `cloud provider` 建立附載均衡資源。

```yaml
# This is a clouds.yaml file, which can be used by OpenStack tools as a source
# of configuration on how to connect to a cloud. If this is your only cloud,
# just put this file in ~/.config/openstack/clouds.yaml and tools like
# python-openstackclient will just work with no further config. (You will need
# to add your password to the auth section)
# If you have more than one cloud account, add the cloud entry to the clouds
# section of your existing file and you can refer to them by name with
# OS_CLOUD=openstack or --os-cloud=openstack
clouds:
  openstack:

    auth:

      auth_url: https://openstack.cloudnative.tw:5000

      application_credential_id: "xxxx"
      application_credential_secret: "xxx"



    region_name: "RegionOne"


    interface: "public"
    identity_api_version: 3
    auth_type: "v3applicationcredential"
```
接著安裝 `cloud-provider-openstack`。當前需安裝至 `kube-system` namespace 中，否則會有 [cannot patch resource](https://github.com/kubernetes/cloud-provider-openstack/issues/2440) 問題。

```bash
$ helm install openstack-ccm cpo/openstack-cloud-controller-manager --version 2.31.1 --create-namespace --namespace cloud-provider --values openstack-ccm.yaml
NAME: openstack-ccm
LAST DEPLOYED: Sat Mar 16 11:27:54 2024
NAMESPACE: kube-system
STATUS: deployed
REVISION: 1
TEST SUITE: None
```

安裝之後在節點資訊上會有 `ProviderID` 資訊。透過 `kubectl describe node worker1` 可以看到 `ProviderID`

```bash
...
PodCIDR:                      192.168.2.0/24
PodCIDRs:                     192.168.2.0/24
ProviderID:                   openstack:///256a77da-5e68-4009-869c-91f394124de5
...
```

- [cloud-provider-openstack](https://github.com/kubernetes/cloud-provider-openstack)
- [helm | openstack-cloud-controller-manager](https://artifacthub.io/packages/helm/cloud-provider-openstack/openstack-cloud-controller-manager/2.29.1)
### 驗證是否能夠成功建立 Loadbalancer

使用以下宣告式檔案進行驗證：
```yaml
# lb.yaml
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: external-http-nginx-deployment
spec:
  replicas: 2
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx
        ports:
        - containerPort: 80
---
kind: Service
apiVersion: v1
metadata:
  name: external-http-nginx-service
  annotations:
　　 # 下面三個 annotation 需要依照當前 Openstack 環境而變化
    service.beta.kubernetes.io/openstack-internal-load-balancer: "false"
    loadbalancer.openstack.org/floating-network-id: "7d3045xxxxxxxx5e3064f6"
    loadbalancer.openstack.org/floating-subnet-id: "346c61xxxxxxx-7ddcc9ce18d6"
spec:
  selector:
    app: nginx
  type: LoadBalancer
  ports:
  - name: http
    port: 80
    targetPort: 80
```
使用以下部署
```bash
$ kubectl apply -f lb.yaml
```
驗證 `SVC` 資源，成功分配 `EXTERNAL-IP`。
```bash
$ kubectl get svc
NAME                          TYPE           CLUSTER-IP     EXTERNAL-IP       PORT(S)        AGE
external-http-nginx-service   LoadBalancer   10.107.33.45   xxx.xxx.xxx.xxx   80:30303/TCP   17s
```

在 Openstack 平台上的 `Project/Network/Load Balancers`，可以見到其 `xxx.xxx.xxx.xxx` 的被建置的資訊。如下圖

![image](https://github.com/CCH0124/O11y-with-quarkus/assets/17800738/3e37afbb-324c-4797-9358-08c51d7f9283)

### Problem 
1. 權限問題
```bash
$ kubectl describe service details
Name:              details
Namespace:         default
Labels:            app=details
                   service=details
Annotations:       <none>
Selector:          app=details
Type:              ClusterIP
IP Family Policy:  SingleStack
IP Families:       IPv4
IP:                10.106.223.193
IPs:               10.106.223.193
Port:              http  9080/TCP
TargetPort:        9080/TCP
Endpoints:         <none>
Session Affinity:  None
Events:
  Type     Reason                  Age                    From                Message
  ----     ------                  ----                   ----                -------
  Warning  SyncLoadBalancerFailed  48s (x777 over 5h52m)  service-controller  Error syncing load balancer: failed to check if load balancer exists before cleanup: Request forbidden: [GET https://xxxxx/v2.0/lbaas/loadbalancers?name=kube_service_kubernetes_default_details], error message: {"faultcode": "Client", "faultstring": "Policy does not allow this request to be performed.", "debuginfo": null}
```

少了 `load-balancer_member` 權限。

2. ProviderID  問題

```bash
$ kubectl describe svc external-http-nginx-service
Name:                     external-http-nginx-service
Namespace:                default
Labels:                   <none>
Annotations:              loadbalancer.openstack.org/floating-network-id: 7d304522-1456-4aef-b953-c9775e3064f6
                          service.beta.kubernetes.io/openstack-internal-load-balancer: false
Selector:                 app=nginx
Type:                     LoadBalancer
IP Family Policy:         SingleStack
IP Families:              IPv4
IP:                       10.109.28.176
IPs:                      10.109.28.176
Port:                     http  80/TCP
TargetPort:               80/TCP
NodePort:                 http  30499/TCP
Endpoints:                10.0.1.180:80,10.0.3.216:80
Session Affinity:         None
External Traffic Policy:  Cluster
Events:
  Type     Reason                  Age               From                Message
  ----     ------                  ----              ----                -------
  Normal   EnsuringLoadBalancer    7s (x3 over 22s)  service-controller  Ensuring load balancer
  Warning  SyncLoadBalancerFailed  7s (x3 over 22s)  service-controller  Error syncing load balancer: failed to ensure load balancer: failed to get subnet to create load balancer for service default/external-http-nginx-service: can't determine instance ID from ProviderID when autodetecting LB subnet: ProviderID "" didn't match expected format "openstack://region/InstanceID"
```
通常建議從新建立 Kubernetes 集群。下面解決方式目前沒成功：

1. kubelet  新增 `--cloud-provider=external`，因此每個節點都要。
```bash
$ sudo vim /etc/systemd/system/kubelet.service.d/10-kubeadm.conf
...
# 新增 --cloud-provider=openstack
Environment="KUBELET_EXTRA_ARGS=--node-ip=172.16.10.154 --cloud-provider=external"
```
2. kube-apiserver
```bash
/etc/kubernetes$ sudo vim manifests/kube-apiserver.yaml

...
  containers:
  - command:
    - kube-apiserver
    - --advertise-address=172.16.10.154
  ....
    - --cloud-provider=external # 新增 
...

```
3. kube controller manager

建立包含雲端配置的機密。
```bash
# Ref. https://github.com/kubernetes/cloud-provider-openstack/blob/master/manifests/controller-manager/cloud-config
$ vim cloud-config
[Global]
region=RegionOne
auth-url=https://xxxxxx
application-credential-id=xxxx
application-credential-secret=xxx

[LoadBalancer]
subnet-id=xxx
floating-network-id=xxx
```

```bash

/etc/kubernetes$ sudo vim manifests/kube-controller-manager.yaml
...
  containers:
  - command:
...
    - --cloud-provider=external # 新增 
...
```

```bash
$ sudo systemctl daemon-reload
$ sudo systemctl restart kubelet
```

官方上文件說明[連接](https://github.com/kubernetes/cloud-provider-openstack/blob/master/docs/openstack-cloud-controller-manager/using-openstack-cloud-controller-manager.md#steps)，基本上在初始整個 Kubernetes 集群時，要給 `--cloud-provider=external` 參數，否則就要如上面步驟做調整但不一定會成功。

3. 應用程序憑證缺少 load-balancer_member

```bash
$ kubectl describe svc external-http-nginx-service
Name:                     external-http-nginx-service
Annotations:              loadbalancer.openstack.org/floating-network-id: 7d304522-1456-4aef-b953-c9775e3064f6
                          loadbalancer.openstack.org/floating-subnet-id: 346c6134-c0fd-46ee-9e15-7ddcc9ce18d6
                          service.beta.kubernetes.io/openstack-internal-load-balancer: false
Selector:                 app=nginx
Type:                     LoadBalancer
...
Events:
  Type     Reason                  Age               From                Message
  ----     ------                  ----              ----                -------
  Normal   EnsuringLoadBalancer    5s (x3 over 21s)  service-controller  Ensuring load balancer
  Warning  SyncLoadBalancerFailed  5s (x3 over 20s)  service-controller  Error syncing load balancer: failed to ensure load balancer: error getting loadbalancer for Service default/external-http-nginx-service: Request forbidden: [GET https://openstack.cloudnative.tw:9876/v2.0/lbaas/loadbalancers?name=kube_service_kubernetes_default_external-http-nginx-service], error message: {"faultcode": "Client", "faultstring": "Policy does not allow this request to be performed.", "debuginfo": null}
```

## Install ArgoCD
```bash
$ helm --kubeconfig ~/.kube/infrlab repo add argo https://argoproj.github.io/argo-helm
$ helm --kubeconfig ~/.kube/infrlab  install argo-cd --create-namespace -n argocd argo/argo-cd --version 6.9.2
```
## Install Promethues & Grafana 

新增 Repo 來源
```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
```

獲取 Helm Chart values.yaml 值，並做修正

```bash
$ helm install kube-prometheus-stack prometheus-community/kube-prometheus-stack -n monitor --create-namespace  --version 57.0.3 -f values.yaml
$ vim values.yaml
# 主要為 grafana 的 ingress 修正
...
grafana:
  enabled: true
  ingress:
    ## If true, Grafana Ingress will be created
    ##
    enabled: true

    ## IngressClassName for Grafana Ingress.
    ## Should be provided if Ingress is enable.
    ##
    ingressClassName: cilium 
...
    hosts: []

    ## Path for grafana ingress
    path: /
    tls: []
```
>grafana 密碼預設在 values.yaml 中

部署 `kube-prometheus-stack` Helm chart

```bash
$ helm install kube-prometheus-stack prometheus-community/kube-prometheus-stack -n monitor --create-namespace  --version 57.0.3 -f values.yaml
```

在 Openstack 平台上的 `Project /Network/ Load Balancers` 下可以看到以下的資源被建立，有 loadbalancer、Pool 和 Member 等。

![image](https://github.com/CCH0124/O11y-with-quarkus/assets/17800738/aef5233d-2aae-4ad2-8563-2221782286ec)

在 Openstack 平台上的 `Project /Network/ Security Groups` 建立一個允許進入的流量規則，如下圖
 
![image](https://github.com/CCH0124/O11y-with-quarkus/assets/17800738/c6d393ba-afaf-4753-be1a-26145060639a)

透過 `Service` 資源所分派的 `EXTERNAL-IP`，就可以從外部存取 Grafana 平台。

```bash
$ kubectl get svc -n monitor
NAME                                             TYPE           CLUSTER-IP       EXTERNAL-IP      PORT(S)                      AGE
alertmanager-operated                            ClusterIP      None             <none>           9093/TCP,9094/TCP,9094/UDP   6d2h
cilium-ingress-kube-prometheus-stack-grafana     LoadBalancer   10.108.47.52     xxx.xxx.xxx.xxx   80:31215/TCP,443:32563/TCP   6d2h
...
```

### 參考資源
- [kube-prometheus-stack | artifacthub ](https://artifacthub.io/packages/helm/prometheus-community/kube-prometheus-stack)