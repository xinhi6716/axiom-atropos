# Axiom Atropos

[English](README.md) · [繁體中文](README.zh-TW.md) · **简体中文**

Atropos 为你现有的 agent 提供 66 个研究与工程工作流（技能）。选择技能、定义检查，再审阅证据。

<a id="install"></a>
<a id="install-for-your-host"></a>
<a id="选择你的使用环境"></a>

## 安装

从[版本下载](https://github.com/xinhi6716/axiom-atropos/releases)取得 Windows x86-64 或 Linux x86-64 软件包及 SHA-256 校验码。校验、解压后执行 `bin/atropos install --host codex`（Windows 使用 `bin/atropos.exe`）。支持 `codex`、`claude`、`deepseek`、`antigravity`、`pi`；更新或迁移已有安装时加 `--update`。

原生核心不需要 Python、Node 或 Bun。插件标识保留 `axiom-forge`。从源码构建：`cargo build --release --locked`。详见[完整命令、移植范围与验证方式](docs/rust-runtime.md)。

<a id="begin"></a>
<a id="what-are-you-working-on"></a>
<a id="你现在要做什么"></a>

## 选择工作流

- **研究：**[research-suite](skills/research-suite/SKILL.md) 按问题选用文献检索、假说设计、统计分析与证据评估技能。
- **工程：**[poteto-mode](skills/poteto-mode/SKILL.md) 以 Pstack 的规划、实现、审查与验证流程处理代码修改。

按需要加载技能，不必一次读全部 66 个。

<a id="evidence"></a>
<details>
<summary>流程与进阶工具</summary>

<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 600px)" srcset="assets/atropos-process-zh-CN-dark-mobile.svg" />
  <source media="(max-width: 600px)" srcset="assets/atropos-process-zh-CN-mobile.svg" />
  <source media="(prefers-color-scheme: dark)" srcset="assets/atropos-process-zh-CN-dark.svg" />
  <img src="assets/atropos-process-zh-CN.svg" width="1200" alt="建议流程：选择符合任务的技能，界定范围与交付成果，依工作流执行并保留证据，审阅结果并核对标准。" />
</picture>

[Native bridge](bridge/README.md) 与 [agents](agents/) 支持兼容的主机。可选的上游科学、监看与状态图辅助工具仍需 Python／Node／Java；详见[移植范围](docs/rust-runtime.md)。

</details>

<a id="boundaries"></a>
<a id="before-you-rely-on-it"></a>
<a id="使用前要知道的事"></a>

## 使用限制

- 安装不提供 Python、第三方 MCP server、模型权重或凭证。RSI 是研究方法，不是已部署模型或自我进化运行环境。
- 各主机验证程度不同。Antigravity 与 Pi 只有安装程序测试，没有模型会话验证。详见[兼容性表](docs/compatibility.md)。
- 技能目录安装遇到同名冲突或已修改的软件包内容会停止。不修改个人指令、模型设置或 API key。其他应用程序也可能读取 Pi 的共享技能目录。

[维护流程](docs/maintaining.md) · [MIT 许可](LICENSE) · [来源与许可](licenses/README.md)

本项目独立集成 Lauren Tan 的 Pstack、LIU-31415 的 codex-research 与 K-Dense 科研技能。
