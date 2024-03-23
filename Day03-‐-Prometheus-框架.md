## Architecture
![](https://prometheus.io/assets/architecture.png)

## Prometheus Server

為核心且重要的一部分。提供監控數據蒐集、計算(聚合等)、查詢或儲存的操作，可提供給 Grafana 或 API 使用者可用於視覺化收集的資料。

### [Prometheus Storage](https://prometheus.io/docs/prometheus/latest/storage/)

- Prometheus 使用 time series 方式以自訂義的格式將資料儲存在地端硬碟上
- Prometheus 地端 time series 資料庫，以每兩小時為單位將資料儲存至 block，每個兩小時的 block 由一個目錄組成，該目錄包含一個子目錄（chunks），子目錄有該時間窗口內所有時間序列樣本、metadata 和 index
- index 是對 metrics 和 label 進行索引，接著儲存至子目錄中。chunk 是作為儲存的基本單位，index 與 metadata 是作為子集合
- Prometheus 正在接收的數據其當前 block 會保存在記憶體中，並且不會完全持久化
- 當出現異常時，Prometheus 有 WAL 保護機制可以讓數據定期寫至硬碟中以 chuck 表示，並在恢復時回寫至記憶體

## Service Discovery
Prometheus 可透過配置文件來定義要被監控的目標。官方中有基於檔案方式或是 http 方式，其差異可以參考此官方[文件](https://prometheus.io/docs/prometheus/latest/http_sd/#comparison-between-file-based-sd-and-http-sd)