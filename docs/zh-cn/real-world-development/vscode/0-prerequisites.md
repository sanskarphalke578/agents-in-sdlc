---
title: "练习 0：先决条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

开始 VS Code 练习前，请创建 Tailspin Toys 存储库副本并启动 [Codespace][codespaces]，确认编辑器中的 GitHub Copilot Chat 可正常使用。

## 设置练习存储库

1. 在新浏览器窗口中打开 [Tailspin Toys 模板][tailspin-template]。
2. 选择 **Use this template**，再选择 **Create a new repository**。

   ![“Use this template”按钮](../../../_images/ex0-use-template.png)

3. 如果你参加的是 GitHub 或 Microsoft 举办的活动，请遵循导师的说明；否则，在你有权使用 GitHub Copilot 的组织中创建存储库。
4. 记下存储库路径（**organization-or-user-name/repository-name**）。

## 创建 Codespace

Codespaces 是云端开发环境，可在浏览器中编写、运行和调试代码。

1. 打开新存储库，选择绿色的 **Code** 按钮。
2. 选择 **Codespaces** 选项卡，再选择 **+** 创建 Codespace。
3. 等待 Codespace 创建完成。稍后还会继续使用它。

> [!CAUTION]
> 后续练习会继续使用此 Codespace。现在先让它保持打开，并留在浏览器标签页中。

> [!NOTE]
> 也可以在本地[开发容器][dev-containers]中运行本研讨会。在 VS Code 中打开克隆的存储库，并在出现提示时选择 **Reopen in Container**。

## 使用 GitHub Copilot Chat 和智能体模式

GitHub Codespaces 通常已安装 GitHub Copilot Chat 扩展。若未安装，可从 [Visual Studio Code Marketplace][copilot-chat-extension]安装，或在扩展视图中搜索 **GitHub Copilot Chat** 并选择 **Install**。首次使用时，可能需要登录 GitHub 帐户。

1. 返回 Codespace，在编辑器右侧打开 **Copilot Chat**。
2. 输入 “Hello world” 并发送；如有提示，请按说明完成身份验证。
3. 确认 Copilot Chat 窗口已显示。

## 总结

你已创建练习存储库副本并开始创建 Codespace，接下来会使用它编写代码。

## 下一步

继续学习[练习 1：自定义指令][next-lesson]，向 Copilot 介绍项目规范。

## 资源

- [GitHub Codespaces 概述][codespaces]
- [根据模板创建存储库][template-repository]
- [Codespaces 入门][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[copilot-chat-extension]: https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-chat
[next-lesson]: ../1-custom-instructions/
[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers
