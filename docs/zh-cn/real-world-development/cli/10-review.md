---
title: "第 10 课 - 总结与后续步骤"
description: "回顾 Copilot CLI 工作流程、两个拉取请求、可复用的自定义项和后续资源。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

你使用 GitHub Copilot CLI 完成了 Tailspin Toys 的连续工作流程。你：

- 准备了 Codespace、安装 Copilot CLI、探索项目并找到已创建的筛选功能议题。
- 添加了星级评分，在转发的浏览器中检查结果，并手动合并了第一个拉取请求 (PR)。
- 从筛选功能议题开始，在 Plan 模式中确定方案、通过 Autopilot 模式实现，并在 Interactive 模式中审查。
- 使用自定义指令引导智能体，自定义现有的 `quality-checks` 技能，并使用它运行单元测试、lint 和类型检查。
- 添加 Playwright 模型上下文协议 (MCP) 服务器，并在真实浏览器中探索筛选功能。
- 创建并选择质量保证 (QA) 自定义智能体，评估需求、覆盖率、技能结果和浏览器证据。
- 审查完整的筛选功能更改，并授权 Agent Merge 处理筛选功能 PR。
- 探索用于上下文、模型、会话共享和可选委派给云智能体的斜杠命令。

## 交付的更改

本工作坊包含两个 PR 阶段，每个阶段都基于更新后的 `main` 分支创建独立分支：

1. **星级评分**：在游戏卡片上显示现有的 `starRating`，并明确显示未评分状态。
2. **筛选功能和质量工作流程**：实现筛选功能，更新指令并将其应用于功能，自定义 `quality-checks` 报告，创建 QA 配置，并添加相关测试。

从规划筛选功能到创建 PR，你始终使用同一个对话和分支。为简化本工作坊，我们将这些更改合并到一个 PR 中。

## 不同类型的验证

你通过多种方式检查代码：自动化测试、自己在浏览器中检查，以及通过 MCP 让 Copilot 探索浏览器。`quality-checks` 技能运行单元测试、lint 和类型检查，并按你新设定的格式报告结果。QA 会汇总这些结果，并在 PR 创建前审查需求和测试覆盖率。

新增测试应解决实际缺口。如果 QA 确认无需新增测试，也可能是合理结果。授权合并前，请审查代码和证据；更改后应重新获取受影响部分的验证证据。

## 最佳实践

提供给 Copilot 的上下文和工具会影响它的工作。在本工作坊中，你更新了指令、自定义了技能、创建了 QA 配置并设置了 MCP 服务器。可以在其他对话中复用这些自定义项，并根据团队需求进行调整。指令定义标准，技能描述可重复执行的任务，自定义智能体定义专业角色，MCP 服务器连接外部工具。请审查实际更改和工具结果，而不只是智能体的总结。

根据任务选择**模式和模型**。使用 **Plan** 先考虑方案，使用 **Interactive** 协作完成范围明确的更改，使用 **Autopilot** 处理范围清晰的任务。常规编辑可选择更快的模型；复杂工作则可选择能力更强的模型。

上下文本身仍和基础设施同样重要。清晰说明要构建**什么**、**为什么**以及**如何**构建，会显著影响输出。

## 继续探索

你已完成核心工作流程。还可以了解一些 CLI 功能：

- 使用 `/review` 请求代码审查智能体分析更改。
- 使用 `/rubber-duck` 讨论问题并获取另一种观点。
- 使用 `/fleet` 并行协调独立子任务。
- 使用 `/worktree` 隔离其他任务。
- 使用 `/delegate` 将任务交给 Copilot 云智能体。

## 后续步骤

提高任何工具使用能力的最佳方法就是继续使用它！可以用它编写生产代码、兴趣项目，或多年来一直想构建却未着手的小应用。与团队分享经验并向他人学习，同时继续探索文档。

如果想继续从终端扩展 Tailspin Toys，可以接着学习可选的 [Foundry Backer Concierge 系列][foundry]。若想比较其他工作环境，可查看 [VS Code 工作坊][vscode]、[GitHub Copilot app 工作坊][app]或 [Copilot 云智能体工作坊][cloud]。

## 资源

- [关于 GitHub Copilot CLI][about-cli]
- [Copilot CLI 命令参考][cli-reference]
- [自定义 Copilot CLI][customize-cli]
- [使用 Copilot CLI 管理拉取请求][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
