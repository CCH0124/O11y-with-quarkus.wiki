## Metric
Metric(指標)代表了一種用於衡量系統或應用程序某個特定方面或屬性的值的方法。
### [Metric Type](https://prometheus.io/docs/concepts/metric_types/#metric-types)

**Gauges**

表示可以任意上升和下降的單一數值。可用於測量溫度或當前記憶體使用等測量值，該值的特性是隨著時間推移而不斷變化，且是沒有規律。

下面為 Kubernetes 中一個 Pod 使用 CPU 的量。

![image](https://github.com/CCH0124/O11y-with-quarkus/assets/17800738/c8cbd38b-d53d-4311-850f-bf9921cef11e)

**Count**

是一種*累積指標*，是一個遞增計數器，其值只能在重新啟動或重設時設為零。可以使用計數器來表示已服務的請求數、已完成的任務數或錯誤數。

**Histogram**

對觀察結果，通常是請求持續時間或回應時間大小進行取樣。用於表示值分佈的指標(最小值、最大值、中位數...)，它也提供所有觀察值的總和。

**Summary**

與 Histogram 相似，一種用於表示值分佈的指標。但它提供了一些額外的統計信息，例如平均值、中位數和百分位數。

## [Data Model](https://prometheus.io/docs/concepts/data_model/)

指 Prometheus 用於存儲和管理指標數據的數據模型，屬於同一指標和同一組標籤維度的帶時間戳的流。它是一個多維數據模型，其中指標由以下幾個部分組成：

- Metric Name 
  - 指標名稱是對指標的唯一識別符。它通常由一個字符串組成，該字符串描述了指標所測量的內容。像是，`http_requests_total` 是個指標名稱，它表示 HTTP 請求總數。
- Metric Labels 
  - 標籤是鍵值對，用於對指標進行更細粒度的分類，使 Prometheus 的維度資料模型能夠識別相同指標名稱的任何給定標籤組合。例如，`method` 標籤可以用於指示 HTTP 請求的方法（GET、POST、PUT...）。
  - 任何標籤值的變更（包括新增或刪除標籤）都會建立新的時間序列。
- Samples 
  - 樣本形成實際的時間序列資料。
- Notation 
  - 給定指標名稱和一組標籤
  ```
  <metric name>{<label name>=<label value>, ...}
  ```
  ```
  以下為指標名稱為 api_http_requests_total 且標籤為 method="POST" 和 handler="/messages" 的時間序列
  api_http_requests_total{method="POST", handler="/messages"}
  ```

## [Jobs AND Instances](https://prometheus.io/docs/concepts/jobs_instances/)

可以被抓取的端點稱為實例(Instances)，通常對應於單一應用程式。具有相同目的實例的集合稱為作業(Job)，例如為了可擴展性或可靠性而出現的多個相同應用程式。其概念將是 Prometheus 監控系統的基礎。對於 Prometheus 從目標 (target) 獲取數據時，它會自動附加一些標籤到抓取到的時間序列上，這些標籤用於標識被抓取的目標。

**Jobs**

Job 代表一組具有相同目的的 Target。Target 是 Prometheus 可以直接抓取的端點，通常對應於一個單獨應用程式。

**Instances**

Instance 代表一個具體的 Target。它由 <host>:<port> 組成，用於唯一識別一個 Target。

假設有一個 API 應用程式運行在端口 8080 上，但因為需求關係將他擴展成兩個運行的服務。我們可以將這兩個服務配置為一個 Job，並分別創建兩個 Instances 來表示這兩個服務的具體端點：
```
job: java_api

instances:
- node01:8080
- node02:8081
```