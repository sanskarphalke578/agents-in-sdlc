---
title: "练习 4 - 自定义智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## 什么是自定义智能体？

GitHub Copilot 的[自定义智能体][custom-agents-concept]是针对开发工作流中特定任务或领域定制的 AI 助手。通过在 `.github/agents` 文件夹中创建 Markdown 文件，可提供专门指令、最佳实践和领域知识。团队可将专业经验整理为可复用智能体，例如执行 [WCAG][wcag] 检查的无障碍访问智能体。

自定义智能体由项目 `.github/agents` 或全局 `~/.copilot/agents` 中的 Markdown 文件定义。每个文件至少包含 `name` 和 `description` YAML frontmatter，以及描述智能体行为的提示词。

### 自定义智能体与智能体技能

自定义智能体是工作者，技能则是工具。智能体拥有自己的上下文窗口，可协调技能或其他智能体完成任务。本练习中的无障碍访问智能体会根据指南审查和更新网站，也可调用测试或 PR 工作流技能。

> [!NOTE]
> 编写自定义智能体没有唯一正确的方法。应通过测试和迭代找到适合环境及场景的方案。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## 场景

Tailspin Toys 希望所有用户都能访问众筹平台。用户反馈指出暗色主题对比度不足，因此设计团队要求添加可切换的高对比度模式。

## 审查无障碍访问自定义智能体

项目已包含无障碍访问智能体。切换到新的 `accessibility-vscode` 分支，并打开 `.github/agents/accessibility.md`。查看包含 `name` 和 `description` 的 YAML frontmatter，并审查其职责、无障碍最佳实践、HTML/CSS/JavaScript 示例和常见问题。

> [!CAUTION]
> 自定义智能体必须包含 `name` 和 `description` frontmatter。

## 在 Copilot Chat 中使用自定义智能体

1. 在 Copilot Chat 中选择 **Agent**，再从智能体列表中选择 **Accessibility agent**。
2. 发送提示词：

   ```plaintext
   Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
   ```

3. 审查 Copilot 探索项目并提出的更改。它可能会更新 Astro 组件、CSS 和相关测试；后续练习会继续审查并引导工作。

## 总结和后续步骤

你了解了自定义智能体，并在 Copilot Chat 智能体模式中使用无障碍访问智能体。接下来[监控并引导智能体工作][next-lesson]，继续添加浅色模式。

## 资源

- [关于自定义智能体][custom-agents]
- [在 IDE 中创建自定义智能体][creating-custom-agents-ide]
- [VS Code 中的自定义智能体][custom-agents-vscode]
- [自定义智能体配置][custom-agents-config]
- [Awesome Copilot 上的自定义智能体][awesome-copilot-agents]

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
