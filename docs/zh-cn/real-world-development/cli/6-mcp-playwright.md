---
title: "第 6 课 - 使用 Playwright MCP 验证功能"
description: "在 Copilot CLI 中配置 Playwright MCP，并在浏览器中检查筛选功能。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

MCP 服务器可以扩展 Copilot CLI 内置功能之外的工具和服务。本课将了解 Model Context Protocol (MCP)，在 Playwright MCP 尚不可用时添加它，并让智能体通过浏览器检查筛选功能。

## 场景

单元测试和端到端测试很重要，但验证 UI 更新还需要实际与界面交互。Playwright MCP 可让 Copilot 像用户一样操作网站，检查更改是否符合预期。

## 什么是 Model Context Protocol (MCP)？

[Model Context Protocol (MCP)][mcp-blog-post]让 AI 智能体能够与外部工具和服务通信。MCP 服务器充当智能体与外部工具之间的桥梁，每个服务器提供不同的工具和资源，例如：

- **[GitHub MCP Server][github-mcp]**：管理 GitHub 存储库、议题和拉取请求。
- **[Playwright MCP Server][playwright-mcp-server]**：使用 Playwright 自动化浏览器。

GitHub 提供 [MCP 注册表][mcp-registry]，帮助发现并贡献生态系统中的服务器。

> [!CAUTION]
> 应像对待其他依赖项一样对待 MCP 服务器。使用前检查源代码、验证发布者并评估安全影响。

## 添加 Playwright MCP 服务器

如果 Copilot CLI 尚未配置 Playwright MCP，请按以下步骤添加；若已配置，可跳过。

1. 在 Codespace 中启动 Copilot CLI，并输入：

   ```plaintext
   /mcp add
   ```

2. 将名称设为 `playwright`，服务器类型选 **STDIO**，并在 **Command** 中输入：

   ```plaintext
   npx -y @playwright/mcp@latest --headless --no-sandbox
   ```

3. 按 <kbd>Control</kbd>+<kbd>S</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>S</kbd>（Windows/Linux）保存，然后按 <kbd>Esc</kbd> 退出。

## 让 Copilot 使用 Playwright 探索功能

发送以下提示词，让 Copilot 使用 Playwright MCP 验证功能：

```plaintext
Start the app and use Playwright MCP to check filtering against the issue and our plan. Tell me what works and what doesn't, without making changes. Stop the server you started when you're done.
```

Copilot 会启动服务器、使用 Playwright 操作网站、停止服务器并报告结果。阅读报告，确认行为符合预期。

> [!NOTE]
> 通常 Copilot 会自动选择 MCP 服务器，但明确指出工具有助于获得更一致的结果。操作浏览器时，观察它执行的每个步骤。

## 总结和后续步骤

你了解了 MCP 和 Copilot CLI 的集成方式，配置了 Playwright MCP，并让智能体在真实浏览器中检查筛选功能。接下来创建[结合技能和浏览器工具的 QA 自定义智能体][next-lesson]。

## 资源

- [MCP 是什么，为什么大家都在讨论？][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [为 Copilot CLI 添加 MCP 服务器][add-mcp]

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[add-mcp]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers
