# 計算機組織 期末作業總整理：Nand2Tetris Projects 6–12

- **班級 / 學號 / 姓名**：資工二 / 11141230 / 宋明輝
- **課程**：計算機組織 (`ccc115a/_co`)

---

## 每週習題與專案檢驗總表 (Weeks 10–14)

| 第幾週 | 對應章節 | 習題內容 | 檔案與連結 |
| :---: | :---: | :--- | :--- |
| **10** | Project 06 | Hack 組譯器 (Assembler) | [06](../06) |
| **11** | Project 07–08 | 虛擬機翻譯器 (VM Translator) | [08](../08) |
| **12** | Project 10–11 | Jack 語言編譯器 (Jack Compiler) | [11](../11) |
| **13** | Project 12 | Jack 作業系統設計與運作原理 (OS README) | [12/README.md](../12/README.md) |
| **14** | Full Stack | 課程總結：從 Compiler 到 Logic Gates | [14/README.md](../14/README.md) |

---

## 各模組實作摘要

### 1. Project 06 — Hack Assembler (`06/assembler.py`)
- 採用 Two-Pass 架構：第一遍建立標籤 `(LABEL)` 的 ROM 位址對照表；第二遍解析內建符號與 RAM 變數（自位址 16 起配置），將 A-Instruction 與 C-Instruction 轉譯為 16-bit 二進位 `.hack` 機器碼。

### 2. Project 07 & 08 — Virtual Machine Translator (`08/vm_translator.py`)
- 完整支援堆疊算術邏輯指令（`add`, `sub`, `neg`, `eq`, `gt`, `lt`, `and`, `or`, `not`）、8 大記憶體區段 `push`/`pop`、流程控制（`label`, `goto`, `if-goto`）、函式呼叫協定（`function`, `call`, `return`）與 `Sys.init` Bootstrap 開機碼。

### 3. Project 10 & 11 — Jack Compiler (`11/JackCompiler.py`)
- 包含四大核心元件：`JackTokenizer`（詞法分析）、`SymbolTable`（類別與函式作用域符號表）、`VMWriter`（VM 碼輸出）與 `CompilationEngine`（遞迴下降語法分析與程式碼生成），可將 `.jack` 高階程式完整編譯為 `.vm` 檔案。

### 4. Project 12 — Jack Operating System (`12/README.md`)
- 完整解析 Hack 的 Memory-Mapped I/O 架構（RAM `0–24576`）與 Jack OS 八大標準類別（`Sys`, `Memory`, `Math`, `Array`, `String`, `Screen`, `Output`, `Keyboard`）的演算法與實作原理。

### 5. Week 14 — Course Summary (`14/README.md`)
- 由上而下貫穿 **Compiler → VM → Machine (CPU/Memory/IO) → Register/ALU → NAND Logic Gates** 五大抽象層，並以一行程式碼的執行流程串聯軟硬體全貌。
