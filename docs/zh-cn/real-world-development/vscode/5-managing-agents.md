---
title: "练习 5 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义智能体][previous-lesson] |
|:--|

Copilot 处于智能体模式时，会自主探索代码库、提出更改、编辑文件并运行命令。VS Code 会实时显示工具调用和文件编辑。你可以查看差异、接受或撤销单项更改，并通过后续提示词引导会话。

本练习将学习如何：

- 实时监控无障碍访问智能体的工作。
- 审查并接受建议的文件编辑。
- 在同一会话中引导智能体添加浅色模式。

## 场景

无障碍访问智能体正在实现高对比度模式。设计团队又提出添加浅色模式的需求。继续当前会话即可利用已有上下文扩展工作。

## 监控 Copilot 进度

1. 返回上一课的 Copilot Chat 会话。
2. 查看智能体读取的文件、运行的命令和提出的编辑。
3. 对每项文件编辑选择 **Keep** 接受，或选择 **Undo** 撤销。
4. 查看聊天顶部的 **Files changed**，检查本会话修改的文件。
5. 等待高对比度模式实现完成。

> [!NOTE]
> 如果工具调用需要权限，例如运行终端命令，智能体会显示 **Allow** 提示。只批准你认可的命令。

## 引导智能体添加浅色模式

在同一会话中发送：

```plaintext
Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
```

逐项审查新更改。若实现方向不符合预期，可使用聊天输入框旁的 **Stop** 按钮停止，再补充说明。

> [!TIP]
> 通过后续提示词调整当前会话，通常比从头开始更快。可以要求简化 CSS、修正 UI 方向，或扩展键盘快捷键等范围。

## 审查工作集

1. 打开 VS Code 的 **Source Control** 视图。
2. 审查智能体更改的文件和差异，确认 ARIA 属性、键盘操作、语义 HTML 以及 local storage 持久化符合预期。
3. 满意后暂存并提交更改，下一课将发布这些更改。

## 总结和后续步骤

你实时监控并引导智能体，审查和接受文件编辑，并通过后续提示词扩展工作。下一课将发布无障碍访问更改并审查 PR。

## 资源

- [VS Code 中的 Copilot Chat][copilot-chat-vscode]
- [使用智能体模式][agent-mode]

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代改进 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
