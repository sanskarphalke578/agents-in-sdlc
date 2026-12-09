---
title: "练习 2 - GitHub Copilot 云智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义指令][previous-lesson] |
|:--|

技术债务可能包括未解决的问题、需要更新的旧代码，或长期搁置的功能请求。GitHub Copilot 云智能体可以在后台自主更新代码和添加功能，完成后会创建草稿 PR，供开发人员审查。这样可以将重复性工作交给智能体，让开发人员专注于更重要的事项。

本课将介绍：

- 如何自定义代码生成环境。
- 如何确保操作安全。
- 如何编写范围明确的议题。
- 如何将议题分配给 Copilot。

## 场景

Tailspin Toys 有两项适合交给云智能体的任务：为所有导出函数补充 TSDoc 文档注释，以及在游戏详情页显示同一类别的相关游戏，供设计团队测试体验。后者暂时不是最高优先级。云智能体可以异步处理这些工作，你稍后再审查结果。

## 了解 GitHub Copilot 云智能体

[GitHub Copilot 云智能体][copilot-agents]可以在后台执行任务。你可以将 GitHub 议题分配给 Copilot；它会创建草稿拉取请求、准备环境并开始工作。你可以在执行期间或完成后查看会话。解决方案准备好审查时，Copilot 会在拉取请求中通知你。

## 编写范围明确的指令

使用 Copilot 并不意味着可以跳过思考。即使看似简单的任务也可能有复杂细节，因此要遵循[云智能体最佳实践][cloud-agent-best-practices]，明确任务范围。像与 AI 结对编程一样，分阶段开展工作、学习并不断调整。

## 此存储库中的自定义指令

先以只读方式检查存储库中的指令文件，稍后可据此观察它们的效果：

- `.github/copilot-instructions.md`：查看 **Code standards**，尤其是 TypeScript 和 TSDoc 规范。
- `.github/instructions/unit-tests.instructions.md`：查看 `applyTo` frontmatter，它将指令限定在 `**/*.test.ts` 文件。

下一节将把 `Code lacks documentation` 议题分配给云智能体。之后审查生成的 PR 时，留意 TSDoc 文档注释、TypeScript 规范和文件头注释。

## 设置 Copilot 云智能体的开发环境

云智能体使用 [GitHub Actions][github-actions]准备工作环境。可在 `.github/workflows/copilot-setup-steps.yml` 中配置[专用设置工作流][setup-workflow]，在任务开始前安装工具和依赖项。本项目已预先配置此工作流，为智能体准备 Node.js、项目依赖、端到端测试所需浏览器，以及迁移和填充数据的 SQLite 数据库：

```yaml
name: "Copilot Setup Steps"

# 允许你在存储库的“Actions”选项卡中测试设置步骤
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 为你的步骤设置所需的最低权限。Copilot 会使用自己的令牌执行操作。
    permissions:
      # 如果要在设置步骤中克隆存储库（例如安装依赖项），需要 `contents: read` 权限。如果未在设置步骤中克隆存储库，Copilot 会在步骤完成后自动为你克隆。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # 前端/应用设置 - Node.js（整个应用现在基于 Astro + Drizzle/libSQL）
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # 迁移并填充本地 SQLite 数据库，为构建和测试准备数据。
      - name: Set up the database
        run: npm run db:setup
```

此文件与其他 GitHub Actions 工作流类似，包含一个名为 `copilot-setup-steps` 的作业，会在 Copilot 开始处理拉取请求前运行。`workflow_dispatch` 触发器允许你在存储库的 **Actions** 选项卡中手动测试工作流。

## 添加文档

文档缺失或过时会降低开发效率，也会增加维护和新成员上手的难度。Copilot 可以在后台处理这类技术债务。

1. 在新浏览器标签页中打开 github.com 上的存储库。
2. 选择 **Issues** 选项卡，然后选择 **New issue**。
3. 选择 **Blank issue**。
4. 将标题设为 `Code lacks documentation`，并将说明设为：

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

5. 选择 **Create** 创建议题，然后在右侧选择 **Assign to Copilot**，再选择 **Assign**。
6. 打开 **Pull Requests** 选项卡，查找类似 `[WIP]: Code lacks documentation` 的新 PR。稍等片刻，直到 Copilot 创建待办事项。
7. 查看任务列表和 PR 时间线，然后选择 **View session** 观察 Copilot 的工作过程。

> [!NOTE]
> 待办事项可能需要几分钟才会出现在 PR 中。Copilot 正在准备环境、分析项目并制定方案。

## 为游戏详情页添加相关游戏

为设计团队添加相关游戏功能时，也可以把任务交给云智能体。

1. 在存储库中创建一个空白议题，标题设为 `Show related games on the game details page`。
2. 将以下内容设为说明：

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

3. 选择 **Create** 创建议题，再选择 **Assign to Copilot** 和 **Assign**。

   议题评论中出现 👀 表示 Copilot 正在处理。它会在后台工作，无需持续监控；完成后再审查即可。现在可以继续了解自定义智能体。

## 总结和下一步

你了解了如何将议题分配给 [GitHub Copilot 云智能体][copilot-agents]，让它异步处理技术债务、开发功能或迁移代码。你还了解了环境配置、安全操作和明确界定任务范围的重要性。

下一步将创建并使用自定义智能体。云智能体也可以使用 [MCP 服务器][cloud-agent-mcp]，并读取前一课介绍的自定义指令。

## 资源

- [关于 Copilot 云智能体][copilot-agents]
- [将 GitHub 议题分配给 Copilot][assign-issue]
- [Copilot 云智能体设置工作流最佳实践][cloud-agent-best-practices]

| [下一课：自定义智能体 →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
