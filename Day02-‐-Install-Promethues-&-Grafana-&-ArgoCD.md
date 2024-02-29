## Install cloud-provider-openstack

- [cloud-provider-openstack](https://github.com/kubernetes/cloud-provider-openstack)
- [helm | openstack-cloud-controller-manager](https://artifacthub.io/packages/helm/cloud-provider-openstack/openstack-cloud-controller-manager/2.29.1)

```bash
helm repo add cpo https://kubernetes.github.io/cloud-provider-openstack
helm repo update
helm install openstack-ccm cpo/openstack-cloud-controller-manager --values openstack-ccm.yaml
```

```bash
$ helm upgrade openstack-ccm cpo/openstack-cloud-controller-manager --create-namespace --namespace cpo --values openstack-ccm.yaml
NAME: openstack-ccm
LAST DEPLOYED: Thu Feb 29 02:05:42 2024
NAMESPACE: cpo
STATUS: deployed
REVISION: 1
TEST SUITE: None
```
## Install ArgoCD

## Install Promethues & Grafana 