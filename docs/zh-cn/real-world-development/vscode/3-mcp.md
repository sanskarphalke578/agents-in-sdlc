---
title: "练习 3 - 使用 Playwright MCP 服务器测试功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：智能体模式][previous-lesson] · [下一课：自定义智能体 →][next-lesson]

使用智能体模式完成筛选功能后，应在创建拉取请求前确认其在浏览器中正常工作。本练习将连接 **Playwright MCP 服务器**，让 Copilot 操作浏览器测试功能，然后发布分支并创建 PR。

## 什么是 Model Context Protocol (MCP)？

Model Context Protocol (MCP) 为 Copilot 提供与外部工具和服务通信的标准方式。MCP 服务器充当智能体与外部工具之间的桥梁。

![智能体模式与上下文、LLM 和工具交互的示意图，其中包括 MCP 服务器和 VS Code 扩展提供的工具](../../../_images/ex1-mcp-diagram.png)

常见服务器包括可管理 GitHub 存储库、议题和 PR 的 [GitHub MCP Server](https://github.com/github/github-mcp-server)，以及提供浏览器自动化能力的 [Playwright MCP Server](https://github.com/microsoft/playwright-mcp)。GitHub 还维护 [MCP 注册表](https://github.com/mcp)。

> [!CAUTION]
> 将 MCP 服务器视作项目依赖项。使用前检查源代码、验证发布者并评估安全影响，只使用可信服务器。

## 查看 MCP 配置

`.vscode/mcp.json` 配置工作区中的 MCP 服务器。打开文件，确认模板已配置 GitHub 远程服务器：

```json
{
  "servers": {
    "github": {
      "type": "http",
      "url": "https://api.githubcopilot.com/mcp/"
    }
  }
}
```

## 添加 Playwright MCP 服务器

在 `github` 条目旁添加本地 Playwright 服务器：

```json
{
  "servers": {
    "github": {
      "type": "http",
      "url": "https://api.githubcopilot.com/mcp/"
    },
    "playwright": {
      "command": "npx",
      "args": ["@playwright/mcp@latest", "--headless"]
    }
  }
}
```

保存后，可选择配置上方的 **Start** 启动服务器并信任它。VS Code 也会在 Copilot 首次需要工具时启动服务器。若提示缺少浏览器，可运行 `npx playwright install chromium`。

## 测试筛选功能

应用运行在 `http://localhost:4321` 时，提示 Copilot 使用 Playwright MCP 打开浏览器，检查游戏数量、类别筛选、发行商筛选和组合筛选，并报告观察结果及异常。根据议题验收标准审查报告；如发现问题，可要求修复。

Playwright MCP 使用页面无障碍树而非截图，因此智能体会根据带标签的结构化元素操作页面，这也能顺便检查部分无障碍问题。

## 发布分支并创建拉取请求

1. 在 VS Code 的 **Source Control** 面板审查 Copilot 更改并暂存。
2. 生成提交消息并选择 **Publish** 推送分支。
3. 在 Copilot Chat 中选择 **New Chat**，确认 **Agent** 已启用。
4. 提示 Copilot 查找类别和发行商筛选议题，并为当前分支创建关联 PR。按提示授权 GitHub 操作。
5. 打开 PR 检查更改，但暂不合并。

## 总结和后续步骤

你了解了 MCP、添加了 Playwright MCP 服务器、在浏览器中测试筛选功能，并发布分支创建 PR。接下来创建[自定义智能体][next-lesson]，简化无障碍审查等专门任务。

## 资源

- [MCP 是什么，为什么大家都在讨论？][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [GitHub MCP Server][github-mcp-server]
- [GitHub MCP 注册表][mcp-registry]
- [VS Code 中的 MCP 服务器][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
