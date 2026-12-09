---
title: "练习 4 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前几课中，你让 Copilot 云智能体处理了三项改善用户体验和添加功能的任务。云智能体可以异步自主工作，但监控任务仍然很重要。

可通过多种方式管理分配给云智能体的任务，例如使用 GitHub.com 上的[智能体页面][agents-page]。在这个控制台中，可以查看所有带有未关闭 PR 的智能体任务、查看操作记录，还可以引导正在进行的会话。

本课将学习如何：

- 使用智能体页面监控云智能体任务。
- 在会话进行期间引导智能体，要求添加其他功能。

## 场景

团队在要求添加高对比度模式后，发现也应提供浅色模式。由于智能体已经在调整网站样式并添加切换功能，可以进一步引导它同时实现浅色模式。

## 查看 Copilot 云智能体任务

1. 打开 [Copilot 智能体页面](https://github.com/copilot/agents)。
2. 查看主区域和左侧区域中的任务列表，其中应包含文档更新、游戏 API 生成和网站高对比度模式等任务。
3. 选择一个正在运行的任务，查看 Copilot 已执行的步骤，例如检出存储库、准备环境、设置 MCP 服务器和完成任务。

> [!NOTE]
> 显示的具体步骤会根据 Copilot 的工作状态和执行方式而变化。

4. 查看右侧显示的 PR 面板，以监控拉取请求和已更改文件。

## 引导云智能体

现在让智能体在实现高对比度模式时，也添加浅色模式。

1. 选择正在实现高对比度模式的会话。具体标题可能因智能体命名和任务状态而异。
2. 等待会话完成环境设置并开始工作。
3. 在 **Steer active session while Copilot is working** 对话框中输入以下提示词：

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

4. 按 <kbd>Enter</kbd> 发送提示词。
5. 确认 Copilot 已收到提示词并将其纳入任务。

Copilot 会在当前步骤完成后，将新要求加入工作流程。等待它完成期间，可以回顾已学内容。

## 总结和下一步

你使用 Copilot 智能体页面跟踪并引导云智能体任务，也了解了如何调整正在运行的会话范围。接下来将[迭代改进 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot 智能体页面][agents-page]
- [关于自定义智能体][custom-agents]

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代改进 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
