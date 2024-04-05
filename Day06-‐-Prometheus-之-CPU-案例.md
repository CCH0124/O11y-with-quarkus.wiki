嘗試透過一個 Pod 使用 curl 存取 node-export 所抓取的 Metric，其下面為相關於 CPU 的 Metric。
```bash
$ curl http://kube-prometheus-stack-prometheus-node-exporter:9100/metrics | grep "cpu"
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
  0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0# HELP node_cpu_guest_seconds_total Seconds the CPUs spent in guests (VMs) for each mode.
# TYPE node_cpu_guest_seconds_total counter
node_cpu_guest_seconds_total{cpu="0",mode="nice"} 0
node_cpu_guest_seconds_total{cpu="0",mode="user"} 0
node_cpu_guest_seconds_total{cpu="1",mode="nice"} 0
node_cpu_guest_seconds_total{cpu="1",mode="user"} 0
# HELP node_cpu_seconds_total Seconds the CPUs spent in each mode.
# TYPE node_cpu_seconds_total counter
node_cpu_seconds_total{cpu="0",mode="idle"} 3.6304593e+06
node_cpu_seconds_total{cpu="0",mode="iowait"} 1319.58
node_cpu_seconds_total{cpu="0",mode="irq"} 0
node_cpu_seconds_total{cpu="0",mode="nice"} 462.5
node_cpu_seconds_total{cpu="0",mode="softirq"} 1184.04
node_cpu_seconds_total{cpu="0",mode="steal"} 1208.41
node_cpu_seconds_total{cpu="0",mode="system"} 32841.61
node_cpu_seconds_total{cpu="0",mode="user"} 50213.49
node_cpu_seconds_total{cpu="1",mode="idle"} 3.63185007e+06
node_cpu_seconds_total{cpu="1",mode="iowait"} 1260.66
node_cpu_seconds_total{cpu="1",mode="irq"} 0
node_cpu_seconds_total{cpu="1",mode="nice"} 463.64
node_cpu_seconds_total{cpu="1",mode="softirq"} 1126.72
node_cpu_seconds_total{cpu="1",mode="steal"} 1178.43
node_cpu_seconds_total{cpu="1",mode="system"} 32792.91
node_cpu_seconds_total{cpu="1",mode="user"} 50178.04
...
```

CPU 使用率是以