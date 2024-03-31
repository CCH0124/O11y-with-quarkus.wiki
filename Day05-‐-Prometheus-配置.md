前面使用 `kube-prometheus-stack` chart 安裝環境，並使用預設 `values.yaml` 檔案。從官方的 [Chart.yaml](https://github.com/prometheus-community/helm-charts/blob/main/charts/kube-prometheus-stack/Chart.yaml) 檔案來看，其中整合了 grafana、node-exporter、windows-exporter、kube-state-metrics 和 CRD 的組件，因此安裝時可以一次性安裝這寫整合的資源，但也可以從  `kube-prometheus-stack` chart 中 `values.yaml` 選擇不安裝。

以下會大致選擇一些 `values.yaml` 配置進行說明

- prometheus.prometheusSpec.scrapeInterval 採集時間間隔，預設 30s
- prometheus.prometheusSpec.evaluationInterval 監控數據規則評估頻率，當設定一個記憶體 > 80% 的告警規則，多就執行一次此規則
- prometheus.prometheusSpec.additionalScrapeConfigs 指定額外的 Prometheus 抓取配置(Scrape Config)。 抓取配置會被附加到 Prometheus Operator 所產生的配置中。更多訊息可參考官方[scrape_config](https://prometheus.io/docs/prometheus/latest/configuration/configuration/#scrape_config)文件

## Prometheus CRD
Prometheus CRD 目的是簡化和自動化 Kubernetes 基於 Prometheus 的監控堆疊的配置。這樣其 Prometheus 相關元件的生命週期更貼近 Kubernetes，使配置複雜度降低。其 CRD 提供了以下，詳細資源介紹可參閱官方[文件](https://github.com/prometheus-operator/prometheus-operator/tree/main?tab=readme-ov-file#customresourcedefinitions)
- Prometheus
- PrometheusAgent
- Alertmanager
- ThanosRuler
- ServiceMonitor
- PodMonitor
- Probe
- ScrapeConfig
- PrometheusRule
- AlertmanagerConfig

我們以 node-export 為例，從部署 `kube-prometheus-stack` chart 中可以發現是透過 `ServiceMonitor` 這個 CRD 進行配置。
```bash
$ kubectl get serviceMonitor -A
NAMESPACE   NAME                                             AGE
monitor     kube-prometheus-stack-alertmanager               14d
...
monitor     kube-prometheus-stack-prometheus-node-exporter   14d
```

`ServiceMonitor` Operator 會根據 API 中物件的目前狀態自動產生 Prometheus 抓取配置。架構圖如下
![](https://github.com/prometheus-operator/prometheus-operator/blob/main/Documentation/img/custom-metrics-elements.png?raw=true)

`Prometheus Operator` 是一個相當重要的角色，其負責讀取 CRD 資源，並做配置。

查看 `ServiceMonitor` 如何配置 node-export，下面為配置內容。
```bash

$ kubectl  -n monitor  describe serviceMonitor kube-prometheus-stack-prometheus-node-exporter
Name:         kube-prometheus-stack-prometheus-node-exporter
Namespace:    monitor
Labels:       app.kubernetes.io/component=metrics
              app.kubernetes.io/instance=kube-prometheus-stack
              app.kubernetes.io/managed-by=Helm
              app.kubernetes.io/name=prometheus-node-exporter
              app.kubernetes.io/part-of=prometheus-node-exporter
              app.kubernetes.io/version=1.7.0
              helm.sh/chart=prometheus-node-exporter-4.31.0
              jobLabel=node-exporter
              release=kube-prometheus-stack
Annotations:  meta.helm.sh/release-name: kube-prometheus-stack
              meta.helm.sh/release-namespace: monitor
API Version:  monitoring.coreos.com/v1
Kind:         ServiceMonitor
Metadata:
  Creation Timestamp:  2024-03-17T02:03:06Z
  Generation:          1
  Resource Version:    3519645
  UID:                 f381e7fe-7b27-40d3-981a-b17ed8ef9b4c
Spec:
  Attach Metadata:
    Node:  false
  Endpoints:
    Port:     http-metrics
    Scheme:   http
  Job Label:  jobLabel
  Selector:
    Match Labels:
      app.kubernetes.io/instance:  kube-prometheus-stack
      app.kubernetes.io/name:      prometheus-node-exporter
Events:                            <none>
```

在架構圖中，`ServiceMonitor` 會透過 `Selector` 欄位去參照到 `Service` 資源。以名為 `kube-prometheus-stack-prometheus-node-exporter` 的 `ServiceMonitor` 來看其抓取符合 `app.kubernetes.io/instance:  kube-prometheus-stack` 和 `app.kubernetes.io/name:      prometheus-node-exporter` 標籤的 `Service` 資源。如下驗證

```
$ kubectl  -n monitor  get svc  -l 'app.kubernetes.io/name in (prometheus-node-exporter), app.kubernetes.io/instance in (kube-prometheus-stack)' --show-labels
NAME                                             TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)    AGE   LABELS
kube-prometheus-stack-prometheus-node-exporter   ClusterIP   10.111.206.250   <none>        9100/TCP   14d   app.kubernetes.io/component=metrics,app.kubernetes.io/instance=kube-prometheus-stack,app.kubernetes.io/managed-by=Helm,app.kubernetes.io/name=prometheus-node-exporter,app.kubernetes.io/part-of=prometheus-node-exporter,app.kubernetes.io/version=1.7.0,helm.sh/chart=prometheus-node-exporter-4.31.0,jobLabel=node-exporter,release=kube-prometheus-stack
```

最後會被配置到 Prometheus 服務 `config-out` 目錄中，並可被抓取 Metric，配置內容如下
```yaml
...
$ cat /etc/prometheus/config_out/prometheus.env.yaml | grep "node-export" -B 20
  - action: drop
    source_labels:
    - __meta_kubernetes_pod_phase
    regex: (Failed|Succeeded)
  - source_labels:
    - __meta_kubernetes_service_name
    target_label: job
    replacement: ${1}
  - target_label: endpoint
    replacement: reloader-web
  - source_labels:
    - __address__
    target_label: __tmp_hash
    modulus: 1
    action: hashmod
  - source_labels:
    - __tmp_hash
    regex: 0
    action: keep
  metric_relabel_configs: []
- job_name: serviceMonitor/monitor/kube-prometheus-stack-prometheus-node-exporter/0
--
  - role: endpoints
    namespaces:
      names:
      - monitor
    attach_metadata:
      node: false
  scheme: http
  relabel_configs:
  - source_labels:
    - job
    target_label: __tmp_prometheus_job_name
  - action: keep
    source_labels:
    - __meta_kubernetes_service_label_app_kubernetes_io_instance
    - __meta_kubernetes_service_labelpresent_app_kubernetes_io_instance
    regex: (kube-prometheus-stack);true
  - action: keep
    source_labels:
    - __meta_kubernetes_service_label_app_kubernetes_io_name
    - __meta_kubernetes_service_labelpresent_app_kubernetes_io_name
    regex: (prometheus-node-exporter);true
```