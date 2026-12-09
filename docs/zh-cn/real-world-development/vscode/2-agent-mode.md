---
title: "练习 2 - 使用 Copilot 智能体模式添加功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

即使简单的应用更新也可能涉及多个文件、测试和调试。Copilot 智能体模式可在 IDE 中自主探索项目、修改相关文件、运行任务并修复发现的问题。

> [!NOTE]
> 智能体模式和云智能体适用于不同场景。智能体模式在 IDE 中执行，可快速交互；云智能体则异步工作，并通过议题和拉取请求与你协作。

本练习将学习 Copilot 智能体模式如何探索项目、协调 UI 和数据层更改，以及如何在合并前审查更改和测试。

## 场景

游戏列表不断增加，用户需要按类别和发行商筛选。上一课已添加发行商辅助函数，本课将使用智能体模式完成数据层、UI 和测试工作。

## 运行 Tailspin Toys 网站

Tailspin Toys 是棋盘游戏众筹网站，使用单个 Astro 应用。页面通过 Drizzle ORM 直接查询本地 SQLite 数据库，没有单独后端 API 或客户端 UI 框架。数据访问辅助函数位于 `src/lib/`，交互由标准 DOM API 实现。

1. 返回 Codespace，在终端中更新 `main` 并创建分支：

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

2. 运行 `npm run dev`，并在浏览器中打开 `http://localhost:4321`。查看首页游戏列表和游戏详情页。

## 使用 Copilot 探索待办事项

在 Copilot Chat 中选择 **Agent**，查看存储库议题并了解团队待办事项。Agent 模式可跨文件规划和实现更改、运行终端命令并调用工具。

## 查看指令文件

打开 `.github/instructions/ui.instructions.md`，查看架构、组件设计、可测试性、无障碍访问和 Astro、Tailwind CSS、Drizzle 专项说明。

## 实现筛选功能

筛选功能需要更新数据层逻辑、测试和游戏列表页面。为 Copilot Chat 添加 `ui` 指令文件上下文，确认 **Agent** 和模型选择正确，然后提示 Copilot 根据相关 GitHub 议题实现类别和发行商筛选。已有发行商辅助函数应保留并按需完善；完成前应运行全部测试。开发服务器已启动，不需重复启动。

审查 Copilot 生成的代码和测试，在浏览器中测试新功能，确认后再接受更改。

## 总结和后续步骤

你使用 Copilot Agent Mode 探索项目并协调实现 UI、数据层和测试更改。接下来使用 [Playwright MCP 服务器][next-lesson]测试功能，并为其创建拉取请求。

### 可选探索：实现分页

提示 Copilot 为游戏列表添加分页。考虑页大小是否可由用户选择、是否固定，并遵循现有指令。根据结果继续提供上下文并迭代。

## 资源

- [Copilot ask、edit 和 agent 模式的用途][choose-mode]
- [VS Code 中的智能体模式][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
