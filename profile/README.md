<div align="center">

<img src="https://raw.githubusercontent.com/Replikanti/.github/main/profile/assets/banner.svg" alt="Replikanti, agent-driven debugging and market research" width="100%">

[![Website](https://img.shields.io/badge/Web-replikanti.dev-1e2329?style=flat-square&logo=googlechrome&logoColor=white)](https://replikanti.dev)
[![Email](https://img.shields.io/badge/Mail-martin%40replikanti.dev-1e2329?style=flat-square&logo=gmail&logoColor=white)](mailto:martin@replikanti.dev)
[![Boneli](https://img.shields.io/badge/Boneli-agent_debugging-f6465d?style=flat-square)](https://github.com/Replikanti/boneli)
[![MIE](https://img.shields.io/badge/MIE-BTC_research-F7931A?style=flat-square&logo=bitcoin&logoColor=white)](https://github.com/Replikanti/mie)
[![Agentis](https://img.shields.io/badge/Agentis-agent_runtime-0ecb81?style=flat-square)](https://github.com/Replikanti/agentis)

</div>

Replikanti builds autonomous agents that do real engineering work, and the tools that let them run unattended. Our main work is Boneli, an agent-driven debugger that runs in its own sandbox, and MIE, research software for the BTC perpetual market. We also make an open-core agent runtime, agent federations that take issues to merged pull requests and a harness for driving LLM command line tools. Based in Prague.

```text
bug report → replica → reproduction → root cause → fix → pull request
```

Measure first. A fix, a model tier or a trading rule stays only when a reproduction test, a benchmark or an out-of-sample test shows that it holds. Our agents work through issues, pull requests and CI like any other contributor.

### What we build

| Project | Area | What it is |
|---|---|---|
| [**Boneli**](https://github.com/Replikanti/boneli) | `agent debugging` | Agent-driven debugging, in Rust. Builds a replica of the application with data for every bug, reproduces the bug in it, finds the root cause with verified citations and opens the fix as a pull request. Agents run in our own sandbox runtime with no network and no secrets. The runner is open source under Apache 2.0. In development. |
| [**MIE**](https://github.com/Replikanti/mie) | `btc perps` | Market Intelligence Engine for the BTCUSDT perpetual, in Rust. Maps market state, regime and order flow, measures how the market behaves in each context, and only then looks for strategies. |

### Other projects

| Project | Area | What it is |
|---|---|---|
| [**Agentis**](https://github.com/Replikanti/agentis) | `agent runtime` | Open-core platform for autonomous agents. Rust runtime, agent DSL and evolution engine, with capability-based security and cognitive budgets. |
| [**Agentis Colonies**](https://github.com/Replikanti/agentis-colonies) | `agent federations` | Ready-to-run federations under Apache 2.0. A development colony that takes issues to merged PRs, protocol monitoring and security research. |
| **interviewscam.com** | `dev security` | Community registry of fake job interviews that target developers. It tracks the names, meeting apps and domains each campaign uses. In development. |
| [**flat-cyborg**](https://github.com/Replikanti/flat-cyborg) | `llm cli harness` | PTY harness for driving LLM command line tools such as Claude Code from scripts and daemons, in Rust. |
| [**sdlc-bench**](https://github.com/Replikanti/sdlc-bench) | `benchmark` | Finds the cheapest model and effort tier that still passes, for each class of engineering task. |

### Stack

```yaml
languages:  Rust, Agentis (.ag), TypeScript, Python, Bash
agents:     agent runtime, multi-agent federations, Claude Code automation
sandbox:    Linux namespaces, seccomp, Landlock, cgroup v2
markets:    Binance USDⓈ-M futures, deterministic replay, Parquet
infra:      GitHub Actions, Docker, Terraform
```

### Earlier work

| Project | Period | What it was |
|---|---|---|
| [grand-rounds](https://github.com/Replikanti/agentis-colonies/tree/main/grand-rounds) | 08/2026 – 09/2026 | Rare disease diagnosis and drug repurposing federation for the MVA Hackathon 2026 by Sage Bionetworks. [Innovation Award](https://huggingface.co/spaces/SageBio/rare-disease-real-kid-mva-hackathon-2026/discussions/37) across both tracks |
| [dark-factory](https://github.com/Replikanti/agentis-colonies/tree/main/dark-factory) | 07/2026 – 11/2026 | Autonomous security research federation with invariant fuzzing, symbolic execution with Halmos and fork-state verification. First Immunefi submission rated Critical, closed as a duplicate |
| [Ralph Platform](https://github.com/Replikanti/ralph-platform) | 01/2026 – 03/2026 | Digital labor automation platform built with AI-augmented engineering |
| [FlowLint](https://flowlint.dev) | 11/2025 – 03/2026 | Open-source static analysis suite for n8n with a linting engine, CLI, GitHub App and Chrome extension |

### Work with us

We take on work in agent automation and trading infrastructure. Write to us through the [contact form](https://replikanti.dev/contact.html) or at martin@replikanti.dev.

---

<div align="center"><sub>build the agents · measure what they do · ship what survives</sub></div>
