[![Tokens in motion, ideas brought to life.](assets/tokendance.png)](https://tokendancelab.com/)

**Building infrastructure for the AI era.**

## Open source

| Layer | Project | Summary | Docs & contributing |
| --- | --- | --- | --- |
| **L2 · Workbench** | [AgentHub](https://github.com/TokenDanceLab/agenthub) | Local-first multi-agent ADE. Bring any harness, run autonomous agents in parallel Git worktrees, and ship clean branches. ([Website](https://hub.tokendancelab.com/)) | [Architecture](https://github.com/TokenDanceLab/agenthub/blob/master/docs/architecture.md) · [Contributing](https://github.com/TokenDanceLab/agenthub/blob/master/CONTRIBUTING.md) |
| **L1 · Coding CLI** | [TokenDance Code](https://github.com/TokenDanceLab/tokendance-code) | First-party coding CLI (`tokendance`, `run`, `acp`) with `os.Root` workspace tools, `apply_patch`, persistent sessions, `SKILL.md`, and stdio MCP. | [Design](https://github.com/TokenDanceLab/tokendance-code/blob/main/DESIGN.md) · [Contributing](https://github.com/TokenDanceLab/tokendance-code/blob/main/CONTRIBUTING.md) |
| **L0 · Go Kernel** | [TokenDance Agent SDK](https://github.com/TokenDanceLab/agent-sdk-go) | Pure-Go agent execution kernel with typed Go tools, recoverable errors, durable journals, and OpenAI/Anthropic adapters. | [Design](https://github.com/TokenDanceLab/agent-sdk-go/blob/main/DESIGN.md) · [Contributing](https://github.com/TokenDanceLab/agent-sdk-go/blob/main/CONTRIBUTING.md) |

## Research

[Qwen4-HyperAlignment](https://github.com/TokenDanceLab/Qwen4-HyperAlignment) — How does a LoRA change the way a model writes? In our Qwen4-35B-A3B tests, the adapter shortened replies while a system prompt made them longer. We measured style, not safety.

[Evaluation](https://github.com/TokenDanceLab/Qwen4-HyperAlignment/blob/main/MODEL_CARD.md) · [Hugging Face](https://huggingface.co/TokenDanceLab/Qwen4-HyperAlignment) · [ModelScope](https://www.modelscope.cn/models/TokenDanceLab/Qwen4-HyperAlignment)

---

[Website](https://tokendancelab.com/) · [Chat](https://chat.tokendancelab.com/) · [Gateway](https://api.tokendancelab.com/) · [Docs](https://tokendancelab.com/docs/) · [Status](https://status.tokendancelab.com/)

<details>
<summary>中文介绍 · Quick starts</summary>

让词元跳动，让想法成真。

**[AgentHub](https://github.com/TokenDanceLab/agenthub)** 是开源智能体开发工作台（ADE）。自由接入任意 Harness，让多个自主智能体在独立 Git 工作树中并行开发、自检并交付分支。

[项目主页](https://hub.tokendancelab.com/zh/) · [Website](https://hub.tokendancelab.com/) · [中文指南](https://hub.tokendancelab.com/zh/docs/) · [Getting started](https://hub.tokendancelab.com/docs/) · [Source](https://github.com/TokenDanceLab/agenthub) · [Contributing](https://github.com/TokenDanceLab/agenthub/blob/master/CONTRIBUTING.md)

**[TokenDance Code](https://github.com/TokenDanceLab/tokendance-code)** 是基于 Agent SDK 打造的开源第一方编码 CLI（统一命令 `tokendance`，支持交互、`run` 管道与标准 `acp` 服务端），支持 Windows / macOS / Linux。

[中文说明](https://github.com/TokenDanceLab/tokendance-code/blob/main/README.zh-CN.md) · [Architecture](https://github.com/TokenDanceLab/tokendance-code/blob/main/DESIGN.md) · [Contributing](https://github.com/TokenDanceLab/tokendance-code/blob/main/CONTRIBUTING.md)

**[TokenDance Agent SDK](https://github.com/TokenDanceLab/agent-sdk-go)** 让智能体调用已有的 Go 函数。SDK 会生成参数定义并校验输入。

[中文入门](https://github.com/TokenDanceLab/agent-sdk-go/blob/main/docs/quickstart.zh-CN.md) · [Quick start](https://github.com/TokenDanceLab/agent-sdk-go/blob/main/docs/quickstart.md) · [Go reference](https://pkg.go.dev/github.com/TokenDanceLab/agent-sdk-go) · [Releases](https://github.com/TokenDanceLab/agent-sdk-go/releases) · [Contributing](https://github.com/TokenDanceLab/agent-sdk-go/blob/main/CONTRIBUTING.md)

[观看终端演示](https://github.com/TokenDanceLab/agent-sdk-go/blob/main/docs/quickstart.zh-CN.md#在终端里读代码) · [Watch the terminal demo](https://github.com/TokenDanceLab/agent-sdk-go/blob/main/docs/quickstart.md#explore-go-code-in-the-terminal)

**[Qwen4-HyperAlignment](https://github.com/TokenDanceLab/Qwen4-HyperAlignment)** 对比了微调与系统提示词对回答风格的影响。实验没有证明模型变得更安全。

</details>

<details>
<summary>服务与社区 · Services & community</summary>

[开发者指南](https://tokendancelab.com/zh/docs/) · [Developer guides](https://tokendancelab.com/docs/)

| 服务 · Service | 用途 | What you can do |
| --- | --- | --- |
| [TokenDance Chat](https://chat.tokendancelab.com/) | 与个人助理一起读资料、写初稿，在原对话中继续修改。 | Turn notes into a draft and pick up where you left off. |
| [TokenDance Gateway](https://api.tokendancelab.com/) | 创建模型 API 密钥，查看额度和用量。 | Create a model API key and track quota and usage. |
| [TokenDance Account](https://account.tokendancelab.com/) | 管理登录方式、会话与应用授权。 | Manage sign-in methods, sessions and connected apps. |

[产品目录](https://tokendancelab.com/zh/products/) · [Products](https://tokendancelab.com/products/) · [账号接入](https://account.tokendancelab.com/zh/developers) · [Account integration](https://account.tokendancelab.com/developers) · [Model rankings](https://api.tokendancelab.com/rankings)

[服务状态 · Status](https://status.tokendancelab.com/) · [Atom](https://status.tokendancelab.com/feed.atom) · [参与贡献 · Contributing](https://github.com/TokenDanceLab/.github/blob/main/CONTRIBUTING.md) · [报告安全问题 · Security](https://github.com/TokenDanceLab/.github/blob/main/SECURITY.md) · [社区行为准则 · Code of conduct](https://github.com/TokenDanceLab/.github/blob/main/CODE_OF_CONDUCT.md)

</details>
