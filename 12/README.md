# 12 — Jack 作業系統 OS（nand2tetris Project 12）

Jack OS 是一組**用 Jack 語言寫成的標準函式庫**，位在 VM 程式與硬體之間。
第 09～11 章的程式編譯後會呼叫它：例如 `*`、`/` 會變成呼叫 `Math`，
螢幕輸出呼叫 `Output` / `Screen`，字串常數用 `String`，物件與陣列用 `Memory` / `Array`。

## RAM 記憶體地圖

| 位址 | 用途 |
| --- | --- |
| `0..4` | `SP`、`LCL`、`ARG`、`THIS`、`THAT` 指標 |
| `5..12` | 暫存器（temp） |
| `16..255` | static 變數 |
| `256..2047` | 堆疊（函式呼叫的 stack frame） |
| `2048..16383` | 堆積（heap，物件與陣列放這裡） |
| `16384..24575` | 螢幕（memory-mapped） |
| `24576` | 鍵盤（memory-mapped） |

## 啟動流程

1. VM 啟動時把 `SP` 設為 256，呼叫 `Sys.init`。
2. `Sys.init` 依序初始化 `Memory`、`Array`、`Math`、`String`、`Screen`、`Output`、`Keyboard`。
3. 初始化完成後呼叫 `Main.main`；`main` 返回時進入 `Sys.halt`（無窮迴圈）讓程式停住。

## 記憶體管理

- **堆疊**：函式呼叫時 push/pop 參數、區域變數與回傳位址，形成一個一個 stack frame。
- **堆積**：`Memory.alloc(size)` 從 `RAM[2048]` 開始配置。典型作法是用**空閒串列（free list）**：
  每個區塊前幾個 word 當 header（記錄大小、下一個空閒區塊位址），
  配置時找第一個夠大的區塊並分割（first-fit），`deAlloc` 時把區塊接回串列並合併相鄰空閒區塊。
- `Array.new(size)` 就是 `Memory.alloc`，`dispose()` 就是 `Memory.deAlloc`；陣列本體在 heap 中。
- `peek` / `poke` 則是直接讀寫指定 RAM 位址。

## 物件模型

- `constructor` 用 `Memory.alloc` 配置物件記憶體，再把 `THIS` 指向它。
- `method` 執行時 `THIS` 指向物件本身，所以能存取 field；`function` 沒有 `THIS`。
- 物件其實就是 heap 裡的一塊記憶體，field 依宣告順序排列。

## 螢幕與文字輸出

- 螢幕是 memory-mapped：每個 word 存 **16 個水平像素**，一個像素對應某個 word 的某個 bit。
  畫點就是「算出 word 位址 → 用 bit mask 設 0 或 1」。
- `Screen` 用這個原理實作 `drawPixel`、`drawLine`、`drawRectangle`、`drawCircle`。
- `Output` 使用固定字型點陣表 `charMaps`（每個字元 11×8 點），把字畫進 **23 列 × 64 欄**的文字格；
  游標位置用 static 變數記住，`printChar` 印字後游標右移。

## 鍵盤輸入

- `RAM[24576]` 是鍵盤暫存器：`0` 表示沒按鍵，其他值是按鍵掃描碼。
- `Keyboard` 把掃描碼對應成 ASCII；換行、倒退、方向鍵等特殊鍵用 `128` 之後的編號。
- `readChar` 等到「按下後放開」才回傳；`readLine` / `readInt` 逐字讀到換行為止，並處理倒退鍵。

## 數學與字串

- `Math.multiply` 用**移位相加**、`Math.divide` 用**移位相減**實作，
  因為 Jack 的 `*`、`/` 本身就會呼叫這兩個函式，所以不能用 `*`、`/` 來寫。
- `String` 的內部配置：第 0 格存最大長度、第 1 格存目前長度、之後存字元；
  `intValue` / `setInt` 負責字串與整數互轉。
