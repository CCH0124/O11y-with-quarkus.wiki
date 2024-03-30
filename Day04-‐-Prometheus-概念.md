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

## Data Model