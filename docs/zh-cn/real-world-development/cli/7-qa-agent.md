---
title: "第 7 课 - 创建并使用 QA 智能体"
description: "创建结合议题需求、quality-checks 技能和 Playwright MCP 的 QA 自定义智能体。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

你已使用 `quality-checks` 技能运行自动检查，并使用 Playwright MCP 在浏览器中观察筛选体验。本课将把这些能力整合到自定义智能体中，定义清晰的 QA 流程。

本课将学习如何：

- 了解自定义智能体如何结合指令、技能和 MCP 工具。
- 创建并检查可复用的质量保证配置。
- 选择 QA 智能体，根据筛选议题审查其结果。

## 场景

Tailspin Toys 希望在创建拉取请求（PR）前，一致地检查需求、代码质量、自动化检查、测试覆盖范围和浏览器行为。自定义智能体可以协调 QA 流程并生成可复用报告。

## 什么是自定义智能体？

自定义智能体是通过 Markdown 配置的专用 Copilot。配置文件说明智能体的用途、指令和可用工具。本课将在 `.github/agents/qa.agent.md` 中定义 QA 职责，并在 Copilot CLI 中选择它。

存储库指令定义团队规范；`quality-checks` 技能封装可重复检查；Playwright MCP 提供浏览器工具；QA 配置则指导 Copilot 使用这些能力评估需求并报告发现。QA 不会取代这些组件，也不需要另开对话。

## 创建 QA 配置

1. 返回 Codespace，确认筛选对话处于 Interactive 模式。
2. 提示默认智能体创建 `.github/agents/qa.agent.md`：

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## 检查配置

1. 输入 `/diff` 并打开 `.github/agents/qa.agent.md`。
2. 确认 frontmatter 包含必需的 `description`；`name` 虽为可选，但可提供清晰的显示名称。
3. 确认指令要求 QA 根据需求开展工作、遵循存储库指令、运行 `quality-checks` 技能并使用 Playwright MCP。
4. 确认报告包含证据；修改实现代码前必须征求同意；不得提交更改或创建 PR。
5. 如果缺少职责或边界，要求默认智能体修改配置。

## 根据议题运行 QA

Copilot CLI 在会话开始时加载项目智能体。创建配置后恢复筛选会话，再选择 QA：

1. 输入 `/agent QA`。
2. 发送提示词：

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. 阅读报告，查看它对需求、检查结果和测试覆盖范围的验证证据。

## 总结和后续步骤

你创建了可复用的专用角色，并根据议题和计划审查了它的工作。实现、技能更新、QA 配置、测试和验证报告现已准备好审查。接下来将它们汇总到[功能 PR 并使用 Agent Merge][next-lesson]。

## 资源

- [为 Copilot CLI 创建自定义智能体][create-agents]
- [自定义智能体配置][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
