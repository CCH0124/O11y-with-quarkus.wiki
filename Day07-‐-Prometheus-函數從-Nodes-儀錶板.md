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

1. rate 函數

用於計算 Prometheus 中時間序列在指定時間範圍內的平均變化率，通常以每秒為單位。它透過分析該時間範圍內指標值的增量來計算變化率。


