## Install cloud-provider-openstack

- [cloud-provider-openstack](https://github.com/kubernetes/cloud-provider-openstack)
- [helm | openstack-cloud-controller-manager](https://artifacthub.io/packages/helm/cloud-provider-openstack/openstack-cloud-controller-manager/2.29.1)

```bash
helm repo add cpo https://kubernetes.github.io/cloud-provider-openstack
helm repo update
helm install openstack-ccm cpo/openstack-cloud-controller-manager --values openstack-ccm.yaml
```
openstack-ccm.yaml 可參考此[連結](https://github.com/kubernetes/cloud-provider-openstack/blob/master/docs/openstack-cloud-controller-manager/using-openstack-cloud-controller-manager.md#config-openstack-cloud-controller-manager)

```bash
$ helm upgrade openstack-ccm cpo/openstack-cloud-controller-manager --create-namespace --namespace cpo --values openstack-ccm.yaml
NAME: openstack-ccm
LAST DEPLOYED: Thu Feb 29 02:05:42 2024
NAMESPACE: cpo
STATUS: deployed
REVISION: 1
TEST SUITE: None
```


### Problem 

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
## Install ArgoCD

## Install Promethues & Grafana 