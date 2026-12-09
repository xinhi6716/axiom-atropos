# Axiom Atropos

[English](README.md) · **繁體中文** · [简体中文](README.zh-CN.md)

Atropos 為你現有的 agent 提供 66 個研究與工程工作流（技能）。選擇技能、定義檢查，再審閱證據。

<a id="install"></a>
<a id="install-for-your-host"></a>
<a id="選擇你的使用環境"></a>

## 安裝

從[版本下載](https://github.com/xinhi6716/axiom-atropos/releases)取得 Windows x86-64 或 Linux x86-64 套件及 SHA-256 檢查碼。驗證、解壓縮後執行 `bin/atropos install --host codex`（Windows 使用 `bin/atropos.exe`）。支援 `codex`、`claude`、`deepseek`、`antigravity`、`pi`；更新或遷移既有安裝時加 `--update`。

原生核心不需要 Python、Node 或 Bun。插件識別保留 `axiom-forge`。從原始碼建置：`cargo build --release --locked`。詳見[完整指令、移植範圍與驗證方式](docs/rust-runtime.md)。

<a id="begin"></a>
<a id="what-are-you-working-on"></a>
<a id="你現在要做什麼"></a>

## 選擇工作流

- **研究：**[research-suite](skills/research-suite/SKILL.md) 按問題選用文獻檢索、假說設計、統計分析與證據評估技能。
- **工程：**[poteto-mode](skills/poteto-mode/SKILL.md) 以 Pstack 的規劃、實作、審查與驗證流程處理程式修改。

按需要載入技能，不必一次讀全部 66 個。

<a id="evidence"></a>
<details>
<summary>流程與進階工具</summary>

<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 600px)" srcset="assets/atropos-process-zh-TW-dark-mobile.svg" />
  <source media="(max-width: 600px)" srcset="assets/atropos-process-zh-TW-mobile.svg" />
  <source media="(prefers-color-scheme: dark)" srcset="assets/atropos-process-zh-TW-dark.svg" />
  <img src="assets/atropos-process-zh-TW.svg" width="1200" alt="建議流程：選擇符合任務的技能，界定範圍與交付成果，依工作流執行並保留證據，審閱結果並核對標準。" />
</picture>

[Native bridge](bridge/README.md) 與 [agents](agents/) 支援相容的主機。選用的上游科學、監看與狀態圖輔助工具仍需 Python／Node／Java；詳見[移植範圍](docs/rust-runtime.md)。

</details>

<a id="boundaries"></a>
<a id="before-you-rely-on-it"></a>
<a id="使用前要知道的事"></a>

## 使用限制

- 安裝不提供 Python、第三方 MCP server、模型權重或憑證。RSI 是研究方法，不是已部署模型或自我進化執行環境。
- 各主機驗證程度不同。Antigravity 與 Pi 只有安裝程式測試，沒有模型對話驗證。詳見[相容性表](docs/compatibility.md)。
- 技能目錄安裝遇到同名衝突或已修改的套件內容會停止。不修改個人指令、模型設定或 API key。其他應用程式也可能讀取 Pi 的共用技能目錄。

[維護流程](docs/maintaining.md) · [MIT 授權](LICENSE) · [來源與授權](licenses/README.md)

本專案獨立整合 Lauren Tan 的 Pstack、LIU-31415 的 codex-research 與 K-Dense 科研技能。
