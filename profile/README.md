<img src="https://raw.githubusercontent.com/TokenDanceLab/.github/main/profile/assets/tokendance-mark.svg" width="56" height="56" alt="TokenDance">

# TokenDance Lab

让词元跳动，让想法成真。Tokens in motion. Ideas brought to life.

我们开发个人 AI 助理和开源编程工具。欢迎从 [AgentHub](https://hub.tokendancelab.com/zh/) 开始参与开源协作。

We build a personal AI assistant and open-source tools for developers. Explore [AgentHub](https://hub.tokendancelab.com/) to get involved.

## [AgentHub](https://github.com/TokenDanceLab/AgentHub) · 开源工作台

从本地仓库开始，交给智能体一个任务，检查差异再决定是否接受。团队可以自托管 Hub，共享会话和审批记录。

Start with a local repository. Give an agent a task and review the diff before accepting changes. Teams can host their own Hub for shared conversations and approvals.

[中文指南](https://hub.tokendancelab.com/zh/docs/) · [Getting started](https://hub.tokendancelab.com/docs/) · [Source](https://github.com/TokenDanceLab/AgentHub) · [Contributing](https://github.com/TokenDanceLab/AgentHub/blob/master/CONTRIBUTING.md)

## [TokenDance Agent SDK](https://github.com/TokenDanceLab/agent-sdk-go) · Go 开发工具

在 Go 应用里让智能体中途改变计划。用下面的示例试一次。草稿保存后，应用发来「先别发布」，智能体跳过发布，接着写摘要。

Build agents in Go that can change course between tool calls. In this example, a new instruction arrives after the draft is saved. The agent skips publishing and writes a summary.

```sh
go run github.com/TokenDanceLab/agent-sdk-go/examples/steer@v0.1.0
```

Go 1.27.5+ · 无需 API 密钥 · No API key required

[中文示例](https://github.com/TokenDanceLab/agent-sdk-go/blob/main/README.zh-CN.md) · [Quick start](https://github.com/TokenDanceLab/agent-sdk-go#readme) · [Go reference](https://pkg.go.dev/github.com/TokenDanceLab/agent-sdk-go) · [Releases](https://github.com/TokenDanceLab/agent-sdk-go/releases)

## TokenDance 服务 · Hosted services

Chat 和 Account 为闭源服务。[开发文档](https://tokendancelab.com/zh/docs/)介绍公开接口。

Chat and Account are closed source. Our [developer guides](https://tokendancelab.com/docs/) cover the public interfaces.

| 服务 · Service | 用途 | What you can do |
| --- | --- | --- |
| [TokenDance Chat](https://chat.tokendancelab.com/) | 与个人助理一起读资料、写初稿，在原对话中继续修改。 | Turn notes into a draft and pick up where you left off. |
| [TokenDance Gateway](https://api.tokendancelab.com/) | 创建模型 API 密钥，查看额度和用量。 | Create a model API key and track quota and usage. |
| [TokenDance Account](https://account.tokendancelab.com/) | 管理登录方式、会话与应用授权。 | Manage sign-in methods, sessions and connected apps. |

[产品目录](https://tokendancelab.com/zh/products/) · [Products](https://tokendancelab.com/products/) · [账号接入](https://account.tokendancelab.com/zh/developers) · [Account integration](https://account.tokendancelab.com/developers) · [Model rankings](https://api.tokendancelab.com/rankings)

[服务状态 · Status](https://status.tokendancelab.com/) · [Atom](https://status.tokendancelab.com/feed.atom) · [报告安全问题 · Security](https://github.com/TokenDanceLab/.github/blob/main/SECURITY.md) · [社区行为准则 · Code of conduct](https://github.com/TokenDanceLab/.github/blob/main/CODE_OF_CONDUCT.md)
