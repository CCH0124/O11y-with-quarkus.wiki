下圖為 Node Exporter 的 Nodes 儀錶板，裡面有 CPU、Memory、Disk 等指標。我將透過這些監控資源來學習 Prometheus 函數。

![image](https://github.com/CCH0124/O11y-with-quarkus/assets/17800738/f7ff23ad-80ed-426a-87da-1c2656ecd266)

透過點擊 `Explore` 可以查看該儀錶板的查詢語法，如下圖

![image](https://github.com/CCH0124/O11y-with-quarkus/assets/17800738/dc4d0873-c462-4b09-bed5-6c059e911443)

## CPU

點擊了 `Explore` 後，在 CPU usage 這個儀錶板可以看到以下的 Query。對於 172.16.10.171 節點是 2 核 CPU，所以圖像是兩個線條。

```bash
(
  (1 - sum without (mode) (rate(node_cpu_seconds_total{job="node-exporter", mode=~"idle|iowait|steal", instance="172.16.10.171:9100"}[$__rate_interval])))
/ ignoring(cpu) group_left
  count without (cpu, mode) (node_cpu_seconds_total{job="node-exporter", mode="idle", instance="172.16.10.171:9100"})
)
```

1. rate(v range-vector) 函數

用於計算 Prometheus 中時間序列在指定時間範圍內的平均變化率，通常以每秒為單位。它透過分析該時間範圍內指標值的增量來計算變化率。

- 平均變化率: 指的是指定時間範圍內，指標值的平均每秒增量
- 範圍向量(range-vector): 指的是特定時間段內指標及其相關的時間序列資料。 
- 單調性中斷(Breaks in monotonicity): 此函數可以自動處理指標值意外下降的情況。這可能是由於被監控目標的重新啟動或重置所造成的。 Prometheus 將這種下降視為計數器重置，並會相應調整計算結果以保持準確性。
- 推算缺失資料(missed scrapes): 如果 Prometheus 在時間範圍內遺漏了資料收集（即遺漏抓取），此函數會嘗試估算缺失值，以提供更完整的結果。 
- 不完美抓取對齊(imperfect alignment): 此函數還可以補償抓取間隔與指定時間範圍不完全對齊的情況。這可確保計算會考慮請求時間範圍內所有可用的資料。

範例：在 5 分鐘的時間視窗內產生每秒 HTTP 請求的平均速率。
```
rate(http_requests_total[5m])
```

以 CPU usage 中的查詢來看，

```bash
rate(node_cpu_seconds_total{job="node-exporter", mode=~"idle|iowait|steal", instance="172.16.10.171:9100"}[2m])
```

- rate(): 此函數將計算過去 2 分鐘內每個 CPU 模式（idle、iowait 和 steal）的 CPU 使用時間的平均變化率
  - [2m]: 此時間範圍指示函數將分析過去 2 分鐘內的資料
- node_cpu_seconds_total: 此指標表示 CPU 使用時間
  - {job="node-exporter", mode=~"idle|iowait|steal", instance="172.16.10.171:9100"}: 
      - job="node-exporter": 僅選擇來自 node-exporter 匯出的指標資料
      - mode=~"idle|iowait|steal": 僅選擇 CPU 模式為 idle、iowait 或 steal 的指標資料
      - instance="172.16.10.171:9100": 僅選擇來自 IP 位址為 172.16.10.171 且連接埠號碼為 9100 的目標的指標資料

執行該 Query 會得到以下的結果
![image](https://github.com/CCH0124/O11y-with-quarkus/assets/17800738/cd7d4b24-161b-49e0-b805-f4274b35895a)

接著是 `sum without (mode)`，sum 很直覺的就知道是加總，所以關注 `without`。所以可以解釋成 sum 函數在計算總和時忽略 mode 標籤。我們針對下面的語法進行查詢

```
sum without (mode) (rate(node_cpu_seconds_total{job="node-exporter", mode=~"idle|iowait|steal", instance="172.16.10.171:9100"}[2m]))
```

其結果是如下，

![image](https://github.com/CCH0124/O11y-with-quarkus/assets/17800738/96e62e46-74ab-4363-a05f-24e3c03754f7)

以上面查詢來講，`sum without (mode)` 基本上目的就是要把前面提到的 CPU 不同的核做聚合，但聚合條件不包含 `mode`。因此以 `CPU=0` 的結果是將 `model` 為 `idle`、`iowait` 和 `steal` 加總起來。

如果改成 `sum by(cpu)` 透過 `cpu` 進行聚合，其結果會和 `sum without (mode)` 等價，如下圖所示。
```
sum by(cpu) (rate(node_cpu_seconds_total{job="node-exporter", mode=~"idle|iowait|steal", instance="172.16.10.171:9100"}[2m]))
```

![image](https://github.com/CCH0124/O11y-with-quarkus/assets/17800738/7ec4f789-90d7-4584-9ea7-37378a9f28f2)




- [prometheus | rate](https://prometheus.io/docs/prometheus/latest/querying/functions/#rate)
- [stackoverflow | understanding-of-rate-function-of-promql](https://stackoverflow.com/questions/66674880/understanding-of-rate-function-of-promql)
