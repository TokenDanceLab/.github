# Contributing to TokenDance

Start with the project that owns the behavior. [AgentHub](https://github.com/TokenDanceLab/agenthub/blob/master/CONTRIBUTING.md) covers the local coding workbench. The [Go SDK](https://github.com/TokenDanceLab/agent-sdk-go/blob/main/CONTRIBUTING.md) covers the execution loop and its integrations. Each project specifies its own build, tests and review process.

Please follow our [Code of Conduct](CODE_OF_CONDUCT.md). Report security concerns through the [private reporting channel](SECURITY.md).

## Choose a starting point

- **Fix a bug or improve a guide.** Search existing issues, show what happens and describe what you expected. A small, self-contained fix can go straight to review. Include a reproduction or a working example.
- **Change a public contract.** Check the current architecture, reference and active proposals first. Discuss how the change affects callers, saved data or permissions. For a significant change, follow the project's RFC process. See [workbench proposals](https://github.com/TokenDanceLab/agenthub/blob/master/docs/rfcs/README.md) and [SDK proposals](https://github.com/TokenDanceLab/agent-sdk-go/blob/main/docs/rfcs/README.md).
- **Explore a direction.** The project README explains its goals. The roadmap lists open work. For a particular download or module version, use the corresponding release notes.

## Work with a coding agent

Give the agent a way to reproduce the problem and define the scope of the change. Share the project's `AGENTS.md`, the relevant contract and a nearby test. The [AgentHub index](https://github.com/TokenDanceLab/agenthub/blob/master/llms.txt) and [SDK index](https://github.com/TokenDanceLab/agent-sdk-go/blob/main/llms.txt) link to the same public material contributors use.

Use synthetic examples. Keep credentials, private conversations and customer data out of prompts, patches and reports.

Review the complete diff yourself, including generated files and dependency changes. Check that you have the right to contribute any code or assets you include. Run the relevant checks and explain any gaps in coverage. Follow any disclosure requirements in the project’s contribution guide.

## Send a change for review

Keep each pull request focused on one outcome. Include the corresponding tests, examples and reference updates. When a proposal ships, link it to the resulting contract and implementation. Readers should be able to learn the current behavior without reconstructing a design discussion.

Show how to try the change, the result you observed and a failure case where relevant. For visible changes, show the result with a screenshot or a short recording. Link related issues and describe any upgrade steps. For help, open an issue in the project with a minimal example.
