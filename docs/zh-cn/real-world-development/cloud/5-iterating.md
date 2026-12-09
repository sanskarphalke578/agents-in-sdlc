---
title: "练习 5：迭代改进 GitHub Copilot 的工作"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：管理智能体][previous-lesson] |
|:--|

## 审查工作

本系列中，你让 GitHub Copilot 为代码添加文档、为游戏详情页开发相关游戏功能，并实现高对比度和浅色模式。现在可以审查代码更改，并在需要时向 Copilot 提供反馈。

### 场景

使用生成式 AI 不会改变软件设计和 DevOps 的基本原则。仍然需要审查 Copilot 生成的代码，并遵循正常的 DevOps 流程。接下来将审查文档、相关游戏功能和无障碍访问功能的 PR。

## GitHub Copilot 云智能体的安全性

云智能体会在无人监督的情况下异步工作，因此有以下安全限制：

- Copilot 对存储库只有读取权限，只能写入它为任务使用的分支。
- 云智能体在 GitHub Actions 中运行，并使用单独的临时环境。
- GitHub Actions 工作流必须经人工批准后才能运行。
- 默认情况下，[外部资源访问受限](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)，包括 MCP 服务器。

## 审查生成的文档

首先在 GitHub.com 上查看 Copilot 创建的第一个 PR，即为代码添加文档的 PR。

> [!NOTE]
> PR 中可能会出现 Copilot 被防火墙阻止的警告。这是预期行为，因为默认情况下 Copilot 对包括外部 MCP 服务器在内的外部资源访问受限。你可以[自定义或禁用云智能体防火墙][agent-firewall]。

1. 打开存储库中的 **Pull Requests** 选项卡，选择标题类似 **Add missing documentation** 的 PR。
2. 如果 PR 仍带有 **[WIP]** 标记，请等待 Copilot 完成。
3. 选择 **Files changed** 选项卡，审查更改。

   ![Files changed 选项卡](../../../_images/shared-pr-files-changed.png)

4. 检查新增的 TSDoc 文档注释、TypeScript 规范和文件头注释。这些要求来自练习 2 中查看的自定义指令。
5. 返回 **Conversation** 选项卡。如果工作流等待批准，请选择 **Approve and run workflows**。

   ![批准并运行工作流](../../../_images/shared-approve-workflows.png)

6. 等待工作流运行完成，并确认单个 Astro 应用的项目检查通过。

## 请求 GitHub Copilot 更改

可以在 PR 评论或代码行内评论中提及 Copilot，让它启动新会话处理反馈。可要求它：

- 在每个代码文件顶部添加用途说明注释。
- 为 TypeScript 和 Astro 文件添加 TSDoc 文档注释。
- 添加介绍 Astro 应用结构的 README。

1. 在评论中使用 **@copilot** 提出更改请求。
2. 选择 **View Session** 观察 Copilot 的工作；完成后，PR 中会出现新提交。
3. 在 **Files changed** 中审查更新。满意后，可将草稿 PR 标记为准备好审查并合并。

## 审查相关游戏功能

1. 打开标题类似 **Show related games on the game details page** 的 PR。
2. 在 **Files changed** 中审查代码，再返回 **Conversation** 选项卡。
3. 如果工作流等待批准，选择 **Approve and run workflows**，并等待项目检查通过。
4. （可选）在 Codespace 中手动测试相关游戏功能。将 `<branch-name>` 替换为 Copilot 创建的分支名称，例如 `copilot/fix-8`：

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

之后仍可通过 PR 评论要求 Copilot 调整显示的相关游戏数量，或补充文件头注释和 TSDoc 文档注释。

## 审查无障碍访问功能

最后，审查使用无障碍访问自定义智能体实现的功能。PR 应包含练习 3 中要求的高对比度模式，以及练习 4 中追加的浅色模式。

1. 打开标题类似 **Add high contrast mode to website** 的 PR。
2. 在 **Files changed** 选项卡审查代码，重点检查模式切换 UI、使用 local storage 保存偏好、样式更改、ARIA 属性、键盘操作和模式切换代码。
3. 返回 **Conversation** 选项卡。如果工作流等待批准，选择 **Approve and run workflows** 并等待检查通过。
4. （可选）在 Codespace 中检出 Copilot 创建的分支，启动应用，并在浏览器中测试两种模式。确认刷新页面后设置仍然有效。

如发现无障碍问题或改进点，可像处理其他 PR 一样在评论中提及 **@copilot**。

## 可选练习 - 继续委派工作

为存储库创建更多议题并分配给云智能体，练习委派工作。例如：

- 在游戏详情页添加支持者兴趣表单。
- 为游戏列表添加分页。
- 为数据访问辅助函数添加输入验证和错误处理。

## 总结

你已完成云智能体练习，并学会了：

- 检查存储库中的自定义指令，并观察它们对智能体输出的影响。
- 将议题分配给 Copilot 云智能体，并观察它异步准备环境、规划和执行任务。
- 使用无障碍访问自定义智能体实现高对比度和浅色模式。
- 在 Copilot 智能体页面监控并引导会话。
- 审查云智能体创建的 PR，并通过 **@copilot** 请求更改和批准工作流。

## 回顾和后续步骤

云智能体练习到此结束。还可以通过其他环境继续探索：

- 🖥️ **[VS Code 练习](../../vscode/)** — 在 IDE 中使用 Copilot Chat 智能体模式和 MCP。
- 💻 **[CLI 练习](../../cli/)** — 在终端中使用 Plan 和 Autopilot 模式、技能、QA 自定义智能体、Playwright MCP、Agent Merge，以及可选的 `/delegate` 云智能体交接。

也可以尝试将重构或测试覆盖率议题分配给云智能体、为其他领域创建自定义智能体，或为不同技术栈配置 `copilot-setup-steps.yml`。

## 资源

- [GitHub Copilot][github-copilot]
- [关于 Copilot 智能体][copilot-agents]
- [将 GitHub 议题分配给 Copilot][assign-issue]
- [Copilot 云智能体设置工作流最佳实践][cloud-agent-best-practices]
- [配置 Copilot 云智能体防火墙][agent-firewall]

| [← 上一课：管理智能体][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall
[previous-lesson]: ../4-managing-agents/
