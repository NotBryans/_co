# 第13週：Nand2Tetris 作業系統 (Jack OS) 設計與運作原理

Nand2Tetris 第 12 章的作業系統（Jack OS）直接以高階語言 **Jack** 撰寫，編譯成 VM 碼後與應用程式一同執行於 Hack 電腦上，負責在極簡硬體與高階程式之間提供標準函式庫與裝置抽象層。

## 1. 記憶體映射與硬體架構 (Memory-Mapped I/O)
Hack 電腦不需特殊 I/O 指令，OS 直接透過 `Memory.peek()` 與 `Memory.poke()` 讀寫特定 RAM 位址來控制硬體：
- **0 – 15**：虛擬暫存器 (`SP`, `LCL`, `ARG`, `THIS`, `THAT`, `R13-R15`)
- **16 – 255**：Static 靜態變數區段
- **256 – 2047**：Stack 堆疊區段
- **2048 – 16383**：**Heap（堆積）**，供動態記憶體配置使用
- **16384 – 24575**：**Screen（螢幕映射）**，8K Words 對應 256×512 黑白像素
- **24576**：**Keyboard（鍵盤映射）**，即時存放目前按鍵的 ASCII 掃描碼

## 2. 八大核心模組設計與運作原理

### 1. Sys（系統啟動與控制）
- **開機流程**：Bootstrap 呼叫 `Sys.init()`，依序初始化 `Memory`、`Math`、`Screen`、`Output`、`Keyboard`，接著執行 `Main.main()`，最後呼叫 `Sys.halt()` 進入無窮迴圈停機。
- **延遲與錯誤**：`Sys.wait(duration)` 以空迴圈消耗 CPU 週期達成延遲；`Sys.error(code)` 印出錯誤碼並停機。

### 2. Memory（記憶體存取與堆積管理）
- **底層讀寫 (`peek` / `poke`)**：利用 Jack 不檢查陣列邊界的特性，將基底位址設為 `0` 的陣列 `ram = 0`，直接以 `ram[addr]` 存取任意實體位址。
- **動態配置 (`alloc` / `deAlloc`)**：在 Heap 維護 **Free List（空閒區塊鏈結串列）**，每個區塊開頭記錄 `length` 與 `next`。`alloc` 以 First-Fit / Best-Fit 尋找合適區塊切分回傳；`deAlloc` 則將釋放的區塊接回 Free List 重複利用。

### 3. Math（軟體實作乘除與開根號）
Hack ALU 僅支援加減與位元運算，因此由軟體以 **O(n)** 位元演算法實作：
- **乘法 (`multiply`)**：二進位直式乘法（Shift-and-Add），搭配 `twoToThe[0..15]` 查表判斷位元。
- **除法 (`divide`)**：遞迴將除數倍增（`2 * y`），從高位元往低位元決定商數。
- **開根號 (`sqrt`)**：從第 7 位元往第 0 位元二分逼近，檢查 `(y + 2^j)^2 <= x`。

### 4. Array（動態陣列）
- 直接封裝 `Memory.alloc(size)` 與 `Memory.deAlloc(this)`，提供動態長度陣列配置。

### 5. String（字串與數值轉換）
- 以固定容量 `Array` 儲存字元並維護 `length`。
- `intValue()` 與 `setInt(val)` 透過 ASCII 碼位移（`'0' = 48`）與模除 10 完成字串與整數的雙向轉換。

### 6. Screen（像素與幾何繪圖）
- **畫點 (`drawPixel`)**：計算位址 `16384 + (32 * y) + (x / 16)`，再以位元遮罩修改第 `x % 16` 個 bit。
- **畫線 (`drawLine`)**：水平/垂直線直接最佳化；斜線以整數誤差累加（類似 Bresenham 演算法）避免乘除法。
- **矩形與圓形**：皆以逐行繪製水平線加速，圓形利用 `dx = sqrt(r^2 - dy^2)` 畫出水平弦。

### 7. Output（文字模式與點陣字型）
- 將 256×512 螢幕劃分為 23 列 × 64 行文字網格，內建 11×8 點陣字型表並維護游標 `(row, col)`，支援 `printChar`、`printString`、`printInt`、`println`、`backSpace`。

### 8. Keyboard（鍵盤驅動）
- `keyPressed()` 直接透過 `Memory.peek(24576)` 讀取目前按鍵。
- `readChar()` 等待按下並等待放開後才回傳字元，避免重複觸發；`readLine()` 與 `readInt()` 則持續累積字元並處理 Backspace 與 Enter (`128`)。

## 3. 總結
Jack OS 透過分層抽象，將最精簡的 Hack 硬體（Memory-Mapped I/O + 基本 ALU）轉化為具備動態記憶體、數學運算、圖形繪製與互動輸入的完整執行環境。
