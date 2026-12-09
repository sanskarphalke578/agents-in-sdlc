---
title: "练习 3 - 自定义智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## 什么是自定义智能体？

GitHub Copilot 的[自定义智能体][custom-agents-concept]是针对开发工作流中特定任务或领域定制的 AI 助手。通过在存储库的 `.github/agents` 文件夹中创建 Markdown 文件，可以为 Copilot 提供专门的指令、最佳实践、编码模式和领域知识。团队可以将专业经验整理为可复用的智能体，例如执行 [WCAG][wcag] 规范检查的无障碍访问智能体、遵循安全编码实践的安全智能体，或维护一致测试模式的测试智能体。

自定义智能体由项目 `.github/agents` 文件夹或全局 `~/.copilot/agents` 文件夹中的 Markdown 文件定义。每个文件都包含至少带有 `name` 和 `description` 的 YAML frontmatter，以及描述智能体行为、专长和指令的 Markdown 提示词。

### 自定义智能体与智能体技能

自定义智能体和[智能体技能][agent-skills-concept]有些相似：两者主要通过 Markdown 文件定义，并指导 AI 执行任务。可以将自定义智能体理解为工作者，将技能理解为工具。

自定义智能体拥有自己的上下文窗口，并可协调技能甚至其他智能体完成工作。本练习中的无障碍访问智能体会根据无障碍指南审查并更新网站，也可以调用 PR 工作流或测试管理等技能。

> [!NOTE]
> 编写自定义智能体没有唯一正确的方法。与 AI 的其他用法一样，需要通过测试和迭代找到适合环境和场景的方案。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## 场景

Tailspin Toys 希望所有用户都能访问其众筹平台。用户反馈指出，当前暗色主题的文字与背景对比度不足，难以阅读。设计团队因此要求添加可切换的高对比度模式。

本练习将审查已有的无障碍访问自定义智能体，并在 Copilot Chat 中使用它实现高对比度模式。

## 审查无障碍访问自定义智能体

项目已包含无障碍访问自定义智能体。返回 Codespace，打开 `.github/agents/accessibility.md`：

1. 查看包含 `name` 和 `description` 字段的 YAML frontmatter。
2. 阅读后续部分，了解生成无障碍网站代码时的核心职责、最佳实践、HTML/CSS/JavaScript 示例，以及常见问题。

> [!CAUTION]
> 自定义智能体必须包含带有 `name` 和 `description` 的 frontmatter。

## 创建并分配议题

GitHub 上的智能体页面是管理智能体任务的中心位置。可以在这里分配任务、监控进度并提供额外指导。

1. 打开存储库的 **Issues** 选项卡，选择 **New issue**，再选择 **Blank issue**。
2. 将标题设为 `Add high contrast mode to website`。
3. 将说明设为：

   ```plaintext
   We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
   ```

4. 选择 **Create** 创建议题。
5. 在右侧选择 **Assign to Copilot**，从自定义智能体列表中选择 **Accessibility agent**，然后选择 **Assign**。

   ![云智能体分配界面中突出显示自定义智能体和无障碍访问智能体](../../../_images/ex5-select-custom-agent.png)

Copilot 随后会在后台处理任务。

## 总结和下一步

你了解了如何定义自定义智能体，以及如何将任务分配给专用智能体。Copilot 正在实现高对比度模式，接下来将从[智能体页面监控并引导会话][next-lesson]。

## 资源

- [关于自定义智能体][custom-agents]
- [在组织中准备使用自定义智能体][org-custom-agents]
- [在企业中准备使用自定义智能体][enterprise-custom-agents]

| [← 上一课：GitHub Copilot 云智能体][previous-lesson] | [下一课：监控和管理智能体 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
