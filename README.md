# Axiom Atropos

**English** · [繁體中文](README.zh-TW.md) · [简体中文](README.zh-CN.md)

Atropos gives your existing agent 66 research and engineering workflows (skills). Choose a skill, define its checks and review the evidence.

<a id="install"></a>
<a id="install-for-your-host"></a>

## Install

Download the matching Windows x86-64 or Linux x86-64 archive and SHA-256 checksum from [Releases](https://github.com/xinhi6716/axiom-atropos/releases). Verify, extract, and run `bin/atropos install --host codex` (Windows: `bin/atropos.exe`). Supported hosts: `codex`, `claude`, `deepseek`, `antigravity`, `pi`. Use `--update` when updating or migrating an existing installation.

The native core needs no Python, Node or Bun. Plugin identity remains `axiom-forge`. Source build: `cargo build --release --locked`. See [runtime commands, migration boundary and verification](docs/rust-runtime.md).

<a id="begin"></a>
<a id="what-are-you-working-on"></a>

## Choose a workflow

- **Research:** [research-suite](skills/research-suite/SKILL.md) routes a question to literature search, hypothesis design, statistical analysis and evidence critique.
- **Engineering:** [poteto-mode](skills/poteto-mode/SKILL.md) brings Pstack planning, implementation, review and verification to a code change.

Load the skills you need, rather than all 66.

<a id="evidence"></a>
<details>
<summary>Workflow and advanced tools</summary>

<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 600px)" srcset="assets/atropos-process-dark-mobile.svg" />
  <source media="(max-width: 600px)" srcset="assets/atropos-process-mobile.svg" />
  <source media="(prefers-color-scheme: dark)" srcset="assets/atropos-process-dark.svg" />
  <img src="assets/atropos-process.svg" width="1200" alt="Suggested workflow: choose the relevant skill, work with explicit checks, inspect the evidence, review the result." />
</picture>

[Native bridge](bridge/README.md) and [agents](agents/) support compatible hosts. Optional upstream scientific, watcher and statechart helpers retain Python / Node / Java requirements; see the [migration boundary](docs/rust-runtime.md).

</details>

<a id="boundaries"></a>
<a id="before-you-rely-on-it"></a>

## Limits

- Installation does not supply Python, third-party MCP servers, model weights or credentials. RSI is a research method, not a deployed model or self-evolution runtime.
- Host verification differs. Antigravity and Pi have installer tests, not model-session verification. See the [compatibility table](docs/compatibility.md).
- Directory installs stop on same-name conflicts or modified owned content. Personal instructions, model settings and API keys are not edited. Pi’s shared skills directory may also be discovered by other applications.

[Maintenance](docs/maintaining.md) · [MIT License](LICENSE) · [Credits and licenses](licenses/README.md)

An independent integration of Lauren Tan’s Pstack, LIU-31415’s codex-research and K-Dense scientific skills.
