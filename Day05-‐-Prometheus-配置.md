前面使用 `kube-prometheus-stack` helm chart 安裝環境，並使用預設 `values.yaml` 檔案。從官方的 [Chart.yaml](https://github.com/prometheus-community/helm-charts/blob/main/charts/kube-prometheus-stack/Chart.yaml) 檔案來看，其中整合了 grafana、node-exporter、windows-exporter、kube-state-metrics 和 CRD 的組件，因此安裝時可以一次性安裝這寫整合的資源，但也可以從  `kube-prometheus-stack` chart 中 `values.yaml` 選擇不安裝。

以下會大致選擇一些 `values.yaml` 配置進行說明

- prometheus.prometheusSpec.scrapeInterval 採集時間間隔，預設 30s
- prometheus.prometheusSpec.evaluationInterval 監控數據規則評估頻率，當設定一個記憶體 > 80% 的告警規則，多就執行一次此規則
- prometheus.prometheusSpec.additionalScrapeConfigs 