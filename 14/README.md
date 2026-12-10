# 第14週：計算機組織課程總結 — 從 Compiler 到 Logic Gates 的完整旅程

## 1. 我從這門課學到什麼？

在修這門課之前，寫程式對我來說只是在螢幕上打高階語法、按下執行鍵，電腦就「神奇地」跑出結果；硬體和軟體之間彷彿隔著一道黑盒子。透過這學期跟著 **Nand2Tetris** 從底層一路實作上來（包含邏輯閘、硬體架構、VM 翻譯器 `vm_translator.py`、Jack 編譯器 `JackCompiler.py` 到 Jack OS 原理），我第一次真正打通了這層黑盒子。

這門課帶給我最大的收穫，是理解電腦科學最強大的核心思想——**分層抽象（Abstraction）**：每一層只需要專注在「如何實作自己的介面」，同時信任下一層已經完美運作，最終就能把幾顆簡單的 `NAND` 邏輯閘，一步步堆疊成能執行高階語言與作業系統的完整現代電腦。

---

## 2. 整條電腦運作流程（由上而下：Compiler => Gate）

以下以 **Top-Down（從高階軟體到底層硬體）** 的視角，完整串聯這門課的五大層級：

### 第一層：OS + Compiler（作業系統與編譯器）
- **高階程式與 Jack OS**：開發者以人類可讀的高階語言（如 Jack / Python / C）撰寫程式，並呼叫作業系統提供的標準服務（`Sys`, `Memory`, `Math`, `Array`, `String`, `Screen`, `Output`, `Keyboard`），透過 Heap 的 Free List 管理動態記憶體，並用軟體演算法補足硬體沒有的乘除與開根號功能。
- **Compiler（編譯器）**：
  - **前端（語法分析）**：`Tokenizer` 將程式碼拆解為最小單位 Token，`CompilationEngine` 透過遞迴下降分析（Recursive Descent）解析語法結構。
  - **後端（程式碼生成）**：搭配 `SymbolTable` 追蹤類別與函式的變數作用域，將物件導向語法、陣列存取、`if`/`while` 流程控制與運算式，翻譯成與硬體無關的 **VM 中繼碼**。

### 第二層：VM（Virtual Machine 虛擬機）
- **跨平台的橋樑**：VM 採用 **Stack Machine（堆疊機）** 模型，讓編譯器不必直接面對不同 CPU 的複雜暫存器架構（就像 Java JVM 或 Python Bytecode 的概念）。
- **核心機制**：透過 `push` / `pop` 操作 8 個虛擬記憶體區段（`local`, `argument`, `this`, `that`, `constant`, `static`, `pointer`, `temp`），並以 `function`、`call`、`return` 嚴格維護函式呼叫堆疊（Call Stack Frame）與自動回傳位址。
- **VM Translator**：將抽象的堆疊指令逐一翻譯成目標平台（Hack）的組合語言，並在開機時生成 Bootstrap 程式碼（設定 `SP=256` 並呼叫 `Sys.init`）。

### 第三層：Machine（真實電腦系統：CPU + Memory + Disk + IO）
- **Assembler（組譯器）**：將人類看得懂的組合語言符號（如 `@SCREEN`, `D=M+1`, `0;JMP`）解析標籤與變數後，一對一轉成純粹的 16-bit 二進位機器碼（`0` 與 `1`）。
- **CPU 運作週期（Fetch → Decode → Execute）**：
  - CPU 依據程式計數器（PC）從 ROM 讀取指令，解碼控制位元（區分 A-Instruction 位址指令與 C-Instruction 運算指令），決定是否寫入暫存器、存取 RAM 或執行條件跳躍。
- **Memory、Disk 與 I/O**：
  - **Memory-Mapped I/O**：在 Hack 架構中，螢幕（RAM `16384–24575`）與鍵盤（RAM `24576`）直接映射到記憶體位址，讀寫特定位址就等同控制硬體。
  - **延伸至現代真實電腦**：加上永久儲存裝置（SSD/HDD Disk）與檔案系統、中斷機制（Interrupt）及匯流排（Bus），就構成了我們每天使用的電腦架構。

### 第四層：Register + Memory + ALU（暫存器、記憶體與算術邏輯單元）
- **ALU（組合邏輯核心）**：沒有記憶功能，純粹根據輸入與 6 個控制訊號（`zx, nx, zy, ny, f, no`），在一個時脈週期內完成加減法、AND、NOT 與零/負數旗標（`zr`, `ng`）判斷。
- **DFF 與時序邏輯（Sequential Logic）**：引入時脈（Clock）與最基本的記憶元件 **DFF（Data Flip-Flop）**，讓電路擁有「狀態」與「記憶」。
- **記憶體階層堆疊**：
  - `DFF + Mux` → **1-bit 記憶體 (`Bit`)**
  - `16 × Bit` → **16-bit 暫存器 (`Register`)**（CPU 內的 `A`, `D` 暫存器與具備遞增/載入/重置功能的 **PC 程式計數器**）
  - 透過位址解碼器（`DMux` / `Mux`）層層擴充：`Register` → `RAM8` → `RAM64` → `RAM512` → `RAM4K` → `RAM16K`。

### 第五層：Gates（邏輯閘 — 一切的物理起點）
- 整個龐大的電腦世界，最後全都收斂到最底層的布林代數與邏輯閘。
- **通用閘 `NAND`**：只要有 `NAND` 閘，就能造出所有基礎邏輯閘：
  - 基本閘：`Not` → `And` → `Or` → `Xor`
  - 路由與選擇器：`Mux`（多工器）與 `DMux`（解多工器），負責控制資料流向
  - 算術元件：`HalfAdder` → `FullAdder` → `Add16`（16 位元二補數加法器）

---

## 3. 貫穿全流程實例：一行程式 `let x = 1 + 2;` 如何變成電訊號？

1. **Compiler**：解析 `1 + 2` 並查詢 `SymbolTable` 得知 `x` 為 `local 0`，輸出 VM 碼：`push constant 1`、`push constant 2`、`add`、`pop local 0`。
2. **VM Translator**：將這 4 行 VM 碼展開成 Hack 組合語言，操控 `SP` 指標將數值壓入 RAM 堆疊並相加後存入 `LCL + 0`。
3. **Assembler & Machine**：將組合語言轉為 16-bit 二進位機器碼存入 ROM，CPU 依 PC 位址逐條讀取並解碼。
4. **Register / Memory / ALU**：控制訊號將 `1` 與 `2` 送入 `D` 與 `A/M` 暫存器，交給 ALU 執行加法運算，再把結果 `3` 寫回指定 RAM 位址。
5. **Logic Gates**：ALU 內部的 `Add16` 與 RAM 內的 `DFF`/`Mux` 全部由底層 `NAND` 邏輯閘透過高低電位切換完成計算與儲存。

---

## 4. 總結心得

這門課讓我徹底明白「軟體」與「硬體」並不是兩個獨立的世界，而是同一條抽象鏈上的不同層級。從自己寫出 `vm_translator.py` 與 `JackCompiler.py`，到回頭看懂 CPU、ALU 與 NAND 閘如何接住每一條指令，現在再寫任何高階程式（Python、C# 或遊戲腳本）時，腦中都能清楚浮現它在底層記憶體與 CPU 裡實際發生了什麼事，這是這學期最扎實、也最有成就感的收穫。
