## 期末總結

### 我從這門課學到什麼
- 把「電腦怎麼運作」從抽象觀念變成可以自己動手實作的系統：從一個 Nand 閘一路搭到 CPU、編譯器與 OS。
- 理解抽象分層的價值：每一層都建立在下一層的介面上，讓複雜問題可以被拆解、測試與組裝。
- 看懂軟硬體如何銜接：高階程式不是直接在硬體上跑，而是經過編譯、轉譯、組譯，最後變成機器碼由硬體執行。

### 整條流程（從高階程式到硬體執行）
`Jack 高階程式 (.jack)`  
→ **Compiler（10-11）**：語法分析 / 程式碼產生，轉成 `VM 中間碼 (.vm)`  
→ **VM Translator（07-08）**：將堆疊式 VM 指令轉成 `Hack 組合語言 (.asm)`  
→ **Assembler（06）**：將組合語言轉成 `Hack 機器碼 (.hack / 二進位)`  
→ **Machine（05）**：由 `CPU + Memory + ROM` 取指、解碼、執行；執行時透過記憶體映射 I/O 與螢幕/鍵盤互動  
→ 執行過程中需要時呼叫 **OS（12）** 提供的 Math、Memory、Screen、Output、Keyboard、String、Array、Sys 等服務

### 系統分層（由下而上）
1. **Gates（01）**  
   從 Nand 出發，組出 Not、And、Or、Xor、Mux、DMux 等基本邏輯閘，建立所有數位電路的基礎。

2. **Register + Memory + ALU（02-03）**  
   用 Half/Full Adder 組成 Add16、Inc16、ALU，負責算術與邏輯運算；用 DFF 組成 Bit、Register、RAM、PC，讓系統具備儲存狀態與時序控制的能力。

3. **Machine: Real CPU + Memory + I/O（04-05）**  
   定義 Hack 指令格式與記憶體映射，將 ALU、暫存器、PC、RAM、ROM 組成可執行程式的 Computer。CPU 依序完成取指、解碼、執行，形成真正可運作的硬體平台。

4. **VM: Virtual Machine（07-08）**  
   在硬體之上建立堆疊式虛擬機，抽象出 push/pop、算術邏輯、分支與函式呼叫機制，再由 VM Translator 轉成 Hack 組合語言，降低高階語言與實體機器之間的落差。

5. **OS + Compiler（06, 09-12）**  
   Assembler 負責把組合語言變成機器碼；Compiler 把 Jack 高階語言轉成 VM code；OS 用 Jack 實作標準函式庫，提供程式執行期的基本能力，讓應用程式能在自建的平台上運作。

### 作業對應
- `01/`：布林邏輯閘
- `02/`：布林算術與 ALU
- `03/`：暫存器、RAM、PC
- `04/`：Hack 組合語言程式
- `05/`：CPU / Memory / Computer
- `06/`：Assembler
- `07-08/`：VM Translator
- `09/`：Jack 應用程式
- `10-11/`：Jack Compiler（Tokenizer / Parser / Code Generation）
- `12/`：Jack OS

### 心得

以前在許多課堂上，各科知識很常是分開的，甚至不知道可以幹嘛，而上完這堂課後才終於知道為甚麼之前要學那些課，
而其中也靠著AI工具幫忙完成了許多事，不管是除錯，或著是遇到觀念模糊的地方，請 AI 從頭到尾白話解釋一次，在最
後看著程式真的在硬體跑起來時，讓我感受到每塊拼圖終於拼起來了。