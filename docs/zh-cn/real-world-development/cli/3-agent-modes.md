---
title: "第 3 课 - 智能体模式：Plan 和 Autopilot"
description: "使用 Plan 确认方案，用 Autopilot 根据议题构建筛选功能，再以 Interactive 模式审查结果。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

小功能可以快速完成，但较大的更改需要更完善的流程。本课将从 GitHub 议题出发，规划新功能、验证代码和行为，并最终合并更改。

> [!NOTE]
> 后续功能工作会继续使用同一个对话和分支。实际项目中通常会按不同文件类型拆分分支或 PR；本研讨会采用简化方式，以便聚焦核心概念。

本课将学习如何：

- 从 GitHub 议题启动 Copilot 对话。
- 在 Plan 模式中定义需求。
- 使用 Autopilot 模式实现功能。
- 审查代码并在转发的浏览器中手动验证功能。

之后还会更新存储库指令、自定义 `quality-checks` 技能、加入 MCP 验证、创建 QA 智能体并打开功能 PR。

## 场景

Tailspin Toys 的目录不断增长，访问者需要按类别和发行商筛选游戏。议题描述了功能，但组合筛选等细节需要在编码前确认。使用 Plan 模式确定决策，再授权 Autopilot 在明确范围内实现。

## 背景

引入 AI 编程智能体不会改变开发流程的基本步骤：

1. 从描述需求的议题开始。
2. 规划实现内容。
3. 编写并审查代码。
4. 运行测试。
5. 手动验证新功能。
6. 创建拉取请求（PR）。
7. 代码审查和持续集成通过后合并。

遵循这些步骤，可确保 AI 生成的代码满足需求并经过与手写代码相同的验证。

## 对话模式

**对话模式**决定智能体的自主程度。按 <kbd>Shift</kbd>+<kbd>Tab</kbd> 循环切换：

- **Interactive**：与智能体协作；智能体提出更改并等待输入。
- **Plan**：智能体先创建计划，且不能编辑项目文件。
- **Autopilot**：智能体自主编写代码、运行测试并迭代，直至任务完成。

先使用 Plan 模式审查计划，再使用 Autopilot 实现。

## 从议题开始

1. 返回 Codespace，确认星级评分 PR 已合并。
2. 打开终端并更新 `main`，然后创建筛选功能分支：

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

3. 启动 Copilot CLI：

   ```bash
   copilot --yolo
   ```

4. 按两次 <kbd>Tab</kbd> 打开 **Issues** 选项卡，按 <kbd>A</kbd> 显示所有议题。
5. 使用方向键选中 **Allow users to filter games by category and publisher**，按 <kbd>C</kbd> 将议题加入提示词并返回 **Session** 选项卡。

提示词中会出现 `#7` 或类似编号。`#` 可将 GitHub 议题或 PR 加入上下文。

## 规划筛选功能

1. 按 <kbd>Shift</kbd>+<kbd>Tab</kbd> 切换到 Plan 模式，确认提示词下方显示 **Plan**。
2. 在议题引用后输入：

   ```plaintext
   Create a plan for implementing this feature.
   ```

3. 根据偏好回答 Copilot 关于筛选行为的问题。
4. 计划完成后，按 <kbd>Control</kbd>+<kbd>E</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>E</kbd>（Windows/Linux）展开计划，审查内容并要求修订不符合决定的部分。

## 批准 Autopilot

1. 选择 **Accept plan and build on autopilot (recommended)**，或当前版本中含义相同的选项。
2. 确认提示词下方显示 **Autopilot**。
3. 观察 Copilot 按计划生成代码并运行测试。

> [!NOTE]
> 批准后可能会立即开始实现，因此先审查计划。如果 Copilot 报告缺少依赖项或端口冲突，应先解决设置问题，再判断检查是否完成。

## 审查并验证实现

1. 按 <kbd>Shift</kbd>+<kbd>Tab</kbd> 切换到 Interactive 模式。
2. 输入 `/diff`，检查筛选实现和测试，并与议题及计划中的决定进行比较。
3. 按 <kbd>Esc</kbd> 退出差异视图，检查项目检查结果，并要求 Copilot 修复失败项。

## 探索新功能

1. 提示 Copilot 启动应用：

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Codespaces 显示端口 `4321` 可用时，选择 **Open in Browser**。
3. 测试类别筛选、发行商筛选和计划中确定的组合行为。
4. 确认重置和无结果状态符合议题及计划中的决定。
5. 返回 Codespace，让 Copilot 停止它启动的开发服务器。

## 总结和后续步骤

你从 GitHub 议题启动对话，在 Plan 模式中定义需求、用 Autopilot 实现功能、审查代码，并在浏览器中手动验证。接下来将通过[自定义指令][next-lesson]深入了解如何让代码遵循记录的规范。

## 资源

- [GitHub Copilot CLI 中的 Autopilot][autopilot]
- [Copilot CLI 命令参考][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
