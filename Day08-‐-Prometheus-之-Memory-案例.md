## 術語
- Main memory: 稱物理記憶體，描述了高速數據儲存區域，通常是 DRAM
- Virtual memory: 抽象的資源，幾乎是無限和非競爭性。非真實記憶體
- Resident memory: 在 Main memory 中的記憶體
- Anonymous memory: 無檔案系統位置或路徑名的記憶體。包括進程地址空間工作數據，稱為堆(heap)
- Address space: 記憶體的上下文。每個進程和內核都有對應的虛擬地址空間
- Segment: 在虛擬記憶體(Virtual memory)中被標記用於特定用途的區域，例如儲存可執行頁面(Page)或可寫入頁面(Page)
- Instruction text: 指記憶體中的 CPU 指令，通常在一個 Segment 中
- OOM (Out of memory): 指內核檢測到可用記憶低
- Page: 作業系統和 CPU 使用的記憶體單位。是以 4KB 或 8KB 為單位。現在處理器允許多種大小以支援更大的頁(Page)大小
- Page fault: 無效的記憶體存取。在使用按需虛擬記憶體時，這些是正常現象
- Paging: 在主記憶體與儲存設備間交換頁(Page)
- Swapping Linux: 中是指將匿名頁面(anonymous paging)轉移到交換設備(the transfer of swap pages)；UNIX 和其它系統，指將整個進程從主記憶體轉移到交換設備
- Swap: 存放換頁的匿名數據的硬碟區域。可以是儲存設備的一塊空間，也稱物理交換設備(physical swap device) 或是檔案系統檔案，稱交換檔案(swap file)

## Virtual memory