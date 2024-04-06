## 術語
- Processor(處理器)
  - 實體晶片，以核或硬體執行緒(Hardware thread)方式包含了一或多個 CPU
- Core(核)
  - 一個多核處理器(multicore processor)上的一個獨立 CPU 實例
- Hardware thread(硬體執行緒)
  - 在一個核上同時執行多個執行緒的 CPU 架構，每個執行緒是一個獨立的 CPU 實例
- CPU instruction(CPU 指令)
  - 單個 CPU 操作，基於指令集。指令用於算數、記憶體 I/O 以及邏輯控制
- Logical CPU(邏輯 CPU)
  - 虛擬處理器(virtual processor)
  - 一個作業系統的 CPU 實例，並可被調度
- Scheduler(調度)
  - 把 CPU 分配給執行緒運行的內核子系統
- Run queue
  - 一個等待 CPU 服務的可運行執行緒佇列
  - 可能是使用紅黑樹等資料結構儲存可運行執行緒

## CPU 架構

![image](https://github.com/CCH0124/O11y-with-quarkus/assets/17800738/f758e4fc-e8bb-45b6-b81d-2f38e43956b3) 
From (Systems performance, 2/e)

從上圖來看有 8 個 CPU。每個硬體執行緒都可以按邏輯 CPU 尋址。

## CPU Memory Cache
為了提高記憶體 I/O 效能，處理器提供了多種暫存。下圖為結構關係圖，越上層速度越快也越接近 CPU。

![image](https://github.com/CCH0124/O11y-with-quarkus/assets/17800738/3279d61c-5764-4bc7-abd9-40ab833a6dd4)
From (Systems performance, 2/e)

## CPU Run Queues

![](https://camo.githubusercontent.com/9ea6d9c5cfc9fd9208700bccb4a59382ad388f565e19ae365b88784ba2637b2b/68747470733a2f2f692e696d6775722e636f6d2f314e37756233702e706e67)

- New
  -  該 process 正在產生中
- Ready
  - 該 process 具有運行所需的所有可用資源，但 CPU 當前沒有處理此進程的指令
- Running
  - CPU 正在處理此過程的命令
- Waiting
  - 此 process 目前無法運行，因為它正在等待某些資源可用或某些事件發生。例如，process 可能正在等待鍵盤輸入、硬碟訪問請求、process 消息、計時器關閉或子進程完成。
- Terminated
  - 這 process 已經完成

## CPU 使用率
透過測量一段時間內 CPU 實例忙於工作的時間比例，並以百分比呈現。也可以透過 CPU 為運行內核空閒執行緒的時間獲得，這段時間內 CPU 可能運行一些用戶級別應用程式執行緒、內和執行緒或是處理中斷。

CPU 使用率高並不代表存在問題，僅表示系統正在工作。在 CPU 高的時候，效能並不會下降，因為內核有優先級、搶佔和分時共享等應用。這些應用會決定執行緒的運行。

CPU 使用率通常被分為內核與用戶時間。

## User Time/Kernel Time
CPU 花在執行用戶軟體上的時間稱為用戶時間(User Time)；反之執行內核軟體的時間稱為內核時間(Kernel Time)。

內核時間包含
- system calls(系統調用)
- kernel threads(內核執行緒)
- interrupts(中斷)

在整體系統內進行測量時，用戶時間與內核時間之比揭示了負載類型。

- 計算密集的應用程式幾乎把大量時間用於用戶程式碼上，用戶時間與內核時間之比接近 99/1。像是圖像、機器學習等
- I/O 密集應用程式系統調用頻率較高，像是進行網路 I/O 的 Web 服務器的用戶時間與內核時間比約 70/30。

這些數字由多因素決定，用來表示預期的比例。

## Saturated(飽和度)
一個 100% 使用率的 CPU 稱為飽和的。執行緒這種情況會碰到調度延時(scheduler latency)，需等待一段時間才能至 CPU 上運行，因此整體效能會降低。

## Multiprocess, Multithreading
一個有 64 顆 CPU 的系統來說，這表示一個應用程式用滿所有 CPU，可以處理 64 倍的負載。

![image](https://github.com/CCH0124/O11y-with-quarkus/assets/17800738/9864e365-be66-42b3-af20-9f44b7ec4c2f)
From (Systems performance, 2/e)

| Attribute |Multiprocess |Multithreading|
|---|---|---|
|開發|簡單，`fork` 或 `clone` |使用 thread API|
|記憶體開銷|每個 process 不同的地址空間消耗一些記憶體資源|小，只需要額外的棧和暫存器空間，以及存放執行緒局部數據的空間|
|CPU 開銷|fork/clone/exit 與 MMU 開銷|小，API 調用|
|通訊|透過 IPC，導致 CPU 開銷，包含不同地址之間數據移動而導致的上下文切換，除非使用共享記憶體|快，直接訪問共享記憶體，透過同步語法保證數據一致性|
|彈性崩潰|高，process 互相獨立|低，有問題會導致系統崩潰|
|記憶體使用|會有冗餘的記憶體使用，但不同的 process 可用 exit，像系統返回所有記憶體資源|透過系統分配，這會有 CPU 競爭，記憶體被重新使用前會有碎片化|

## node-export 之 CPU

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

綜合以上的 Metric，mode 欄位有很多值，其代表用意如下解釋
- user
  - 用戶時間，不包含 nice
- nice
  - 以 nice 設置的優先級運行的 process 的用戶時間
- system
  - 系統時間(內核)
- iowait
  - I/O 等待
- irq
  - 硬體中斷 CPU 使用率
- softirq
  - 軟體中斷 CPU 使用率
- steal
  - 用在服務其它租戶上的時間
- idle
  - 空閒

Grafana 中 `Node Exporter / Nodes` 的儀錶板，如下圖呈現了 CPU 的使用率

![image](https://github.com/CCH0124/O11y-with-quarkus/assets/17800738/d5241b7b-59a4-472c-a4a8-ed6301f6e6af)
