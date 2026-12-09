---
title: "第 2 课 - 添加星级评分：快速改进"
description: "使用 Copilot CLI 更新游戏卡片，在转发的浏览器中检查更改，并合并第一个拉取请求。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

安装 Copilot CLI 并尝试对话后，现在为项目做第一个小更改。游戏数据中已有星级评分，但首页的游戏卡片尚未显示。让智能体显示已有评分，检查更改，并将其作为第一个拉取请求合并。

本课将学习如何：

- 在功能分支上启动专注的 Copilot 对话。
- 让智能体进行小幅项目更改。
- 使用 `/diff` 审查更改。
- 运行应用，并在转发的浏览器中确认效果。
- 创建并合并第一个拉取请求。

## 场景

Tailspin Toys 中的每款游戏都有星级评分，详情页已显示评分，但首页游戏卡片只显示标题、类别、发行商和描述。本课将让智能体在卡片上显示现有评分，这是适合首次会话的小型独立更改。

## 对话的组成

**对话**是使用 Copilot CLI 处理任务的地方。与 Copilot app 不同，普通 CLI 对话使用终端当前检出的存储库和 Git 分支，不会自动创建专用工作树。保存的对话可供稍后继续；文件和分支仍是磁盘上的常规 Git 状态。

对话中包含提示词和智能体回复、智能体探索和编辑文件时的工具活动，以及可通过 `/diff` 检查的更改。

## 启动对话并请求更改

1. 返回 Codespace。
2. 如果终端未打开，按 <kbd>Control</kbd>+<kbd>`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>`</kbd>（Windows/Linux）。
3. 如有需要，运行：

   ```bash
   copilot --yolo
   ```

4. 输入 `/new` 并按 <kbd>Enter</kbd>，确保开始新会话。
5. 输入以下提示词：

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

Copilot 会探索项目，找到显示游戏详情的文件并生成所需代码。

## 审查差异

合并前应审查所有 AI 生成的更改。

1. 输入 `/diff` 并检查每个更改文件。
2. 确认游戏卡片在评分存在时显示数字评分，在 `starRating` 为 `null` 时显示 `No rating yet`。
3. 确认测试覆盖这两种状态，并查看检查结果。要求 Copilot 修复失败项。
4. 审查结束后按 <kbd>Esc</kbd> 退出差异视图。

> [!NOTE]
> Copilot 与其他生成式 AI 工具一样具有概率性，因此具体代码可能不同。应检查行为，而非要求实现与示例完全相同。

## 检查更改

1. 发送提示词，让 Copilot 启动应用并告知 URL：

   ```plaintext
   Start the app so I can inspect the star-rating change in my browser. Tell me the URL and leave the server running.
   ```

2. Codespaces 显示端口 `4321` 可用时，选择 **Open in Browser**。
3. 确认游戏卡片显示五星制评分。
4. 返回 Copilot，并让它停止启动的服务器：

   ```plaintext
   Stop the development server you started.
   ```

## 创建并合并第一个拉取请求

1. 让默认智能体提交更改：

   ```plaintext
   Commit the reviewed star-rating changes with an appropriate commit message.
   ```

2. 输入 `/pr create`。Copilot CLI 会推送现有提交并显示 PR URL。
3. 打开 PR，审查更改文件和检查结果。
4. 准备就绪后，选择 **Merge pull request** 并确认合并。
5. 返回 Codespace，输入 `/exit` 退出 Copilot CLI，再更新本地 `main`：

   ```bash
   git checkout main
   git pull
   ```

## 总结和后续步骤

你使用 GitHub Copilot CLI 完成并合并了第一个更改：在功能分支上启动对话、更新游戏卡片、审查 `/diff`、在浏览器中验证星级评分并创建 PR。接下来从筛选议题出发，使用 Plan 和 Autopilot 模式构建更大的功能。

## 资源

- [关于 GitHub Copilot CLI][about-copilot-cli]
- [Copilot CLI 命令参考][cli-reference]

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
