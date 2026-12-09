---
title: "第 8 课 - 创建并合并功能 PR"
description: "一起审查筛选、指令、技能更新、QA 配置和测试，然后创建 PR 并使用 Agent Merge。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

筛选功能、指令更新、技能更新、质量保证 (QA) 配置和测试都保存在同一分支上。现在一起审查这些更改并创建拉取请求。之前你手动合并了星级评分 PR；这次将使用 **Agent Merge** 管理合并流程。

> [!NOTE]
> 通常会把功能、指令、技能和 QA 智能体拆分到多个 PR。为了简化研讨会，筛选和质量工作都放在同一对话和分支中，并通过此 PR 提交。

本课将学习如何：

- 了解 Agent Merge 如何自动处理 PR 合并流程。
- 检查完整的功能更改和验证证据。
- 创建筛选 PR。
- 审查后启用 Agent Merge，并确认 PR 已合并。

## 场景

在筛选工作流中，你使用 Copilot 规划、实现并验证了功能。Tailspin Toys 希望自动处理剩余 PR 工作，同时由开发人员掌握合并授权。

## 了解 Agent Merge

**Agent Merge** 会自动处理合并拉取请求所需的剩余工作。启用后，Copilot 会处理阻止 PR 合并的问题，例如修复失败的持续集成 (CI) 检查、回应审查意见，以及在需要时变基；如果存储库允许，之后会启用 GitHub 自动合并。

之前你一直手动选择 **Merge pull request**。启用 Agent Merge 前，先审查工作并确认已准备好合并。

## 使用 Agent Merge 管理 PR

1. 返回 Codespace。
2. 输入 `/agent` 打开智能体列表，选择 **Default** 并按 <kbd>Enter</kbd>。
3. 输入 `/pr create` 创建 PR。
4. 输入 `/pr agentmerge` 启用 Agent Merge。
5. Copilot 会跟踪 PR 的持续集成检查。所有检查通过后，它会执行合并。
6. 确认 Copilot 报告类似 “PR #14 was squash-merged successfully.” 的消息。

> [!IMPORTANT]
> Agent Merge 不会绕过必需审批、分支保护、合并队列、存储库设置或权限限制。如果操作受阻，请查看原因，并在存储库允许时手动完成已审查的合并。

## 总结和后续步骤

你了解了 Agent Merge 如何自动处理合并流程、检查了完整更改和验证证据、创建筛选 PR，并在审查后启用 Agent Merge 确认合并。接下来探索用于上下文、模型、共享和可选云端委派的[更多 Copilot CLI 斜杠命令][next-lesson]。

## 资源

- [使用 Copilot CLI 管理拉取请求][manage-prs]
- [Copilot CLI 命令参考][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
