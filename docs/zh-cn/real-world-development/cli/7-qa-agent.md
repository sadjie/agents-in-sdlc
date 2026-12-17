---
title: "第 7 课 - 创建并使用 QA 智能体"
description: "创建 QA 自定义智能体，将议题要求、quality-checks 技能和 Playwright MCP 结合起来。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

你已使用 `quality-checks` 技能运行自动化检查，并使用 Playwright MCP 在浏览器中观察筛选功能。现在将这些能力整合到自定义智能体中，建立清晰的 QA 流程。

本课将介绍如何：

- 了解自定义智能体如何与指令、技能和 MCP 工具协作。
- 创建并查看可复用的质量保证配置。
- 选择 QA 智能体，根据筛选功能议题审查其结果。

## 场景

Tailspin Toys 希望在打开拉取请求 (PR) 前，始终如一地审查需求、代码质量、自动化检查、测试覆盖率和浏览器行为。自定义智能体可以协调 QA 流程并生成可复用的报告。

## 什么是自定义智能体？

自定义智能体是在 Markdown 配置文件中定义的 Copilot 专业角色。配置文件说明智能体的用途、指令和可用工具。本工作坊会在 `.github/agents/qa.agent.md` 中定义 QA 角色，并在 Copilot CLI 中选择它。

之前使用的自定义功能各司其职：存储库指令说明团队标准；`quality-checks` 技能封装可重复运行的检查；Playwright MCP 提供浏览器工具；QA 配置则告诉 Copilot 如何使用这些能力来评估需求并报告发现。QA 配置不会取代这些功能，也不需要启动另一个对话。

## 创建 QA 配置

创建功能 PR 前，先让 Copilot 创建可复用的 QA 配置。配置中会定义 QA 要执行的检查以及必须遵守的限制。

1. 返回 Codespace，确认筛选功能对话处于 Interactive 模式。
2. 要求默认智能体创建新的自定义智能体：

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## 检查配置

使用新智能体前，先审查其配置，确认 Copilot 捕获了预期的 QA 流程和限制。这样可以避免只想验证功能时，智能体却修改了功能或扩大了工作范围。

1. 输入 `/diff` 并打开 `.github/agents/qa.agent.md`。
2. 阅读 frontmatter。`description` 为必填项；`name` 是可选的，但提供它能让智能体显示清晰的名称。
3. 阅读配置指令，确认 QA 会从需求开始，遵循存储库指令、运行 `quality-checks` 技能并使用 Playwright MCP。
4. 确认 QA 会提供支持性证据，在更改实现代码前征求同意，并且不会提交更改或创建拉取请求。
5. 如果生成的配置遗漏任何职责或限制，请先要求默认智能体修改，再继续。

## 根据议题运行 QA

Copilot CLI 会在启动对话时加载项目智能体。创建配置后，恢复同一个筛选功能对话，再选择 QA，这样它就能使用上下文中已有的议题和规划决定。

1. 使用以下提示启用智能体：

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> 由于刚刚创建了智能体，它可能不会显示在可用智能体列表中，但仍然可以使用上面的命令启用。

2. 使用以下提示，请 QA 智能体审查功能：

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. QA 智能体会开始工作。
4. 完成后阅读它提供的报告。

## 总结与后续步骤

你已在工作流程中添加可复用的专业角色，并审查了它的工作。本课中，你：

- 了解了自定义智能体如何与指令、技能和 MCP 工具协作。
- 创建并检查了可复用的质量保证配置。
- 选择 QA 智能体，并根据筛选功能议题审查了结果。

现在，实现、技能更新、QA 配置、测试和验证报告都已准备好接受审查。接下来，你将[汇总这些内容并创建功能 PR，再使用 Agent Merge][next-lesson]。

## 资源

- [为 Copilot CLI 创建自定义智能体][create-agents]
- [自定义智能体配置][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
