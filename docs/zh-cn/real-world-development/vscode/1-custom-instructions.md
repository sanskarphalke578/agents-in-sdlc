---
title: "练习 1 - 自定义指令（VS Code）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：先决条件][previous-lesson] · [下一课：智能体模式 →][next-lesson]

使用生成式 AI 时，上下文至关重要。[指令文件][instruction-files]可告诉 Copilot 如何生成代码，并提供项目背景、编码规范和文档要求。

本练习将学习如何：

- 查看存储库指令和按路径应用的指令如何为 Copilot 提供上下文。
- 在现有指令下生成筛选功能的数据层基础。
- 在 `.github/copilot-instructions.md` 中添加全局规范，并再次运行相同提示词观察变化。
- 将指令更新和筛选代码提交到 `main`，供下一课使用。

> [!CAUTION]
> Copilot 具有概率性，生成的代码可能不完全遵循规范。本练习关注更新指令前后的行为变化，而非逐字匹配示例。

## 指令文件

### 场景

Tailspin Toys 的开发规范包括：数据层需要单元测试；UI 使用暗色模式并具有现代风格；代码应包含 TSDoc 文档注释；每个文件开头应有说明用途的注释。

### 自定义指令

自定义指令为 Copilot 提供编码风格、库和注释偏好。存储库级 `.github/copilot-instructions.md` 适用于所有请求；`.github/instructions/*.instructions.md` 可针对语言、文件类型或任务提供指导。

> [!NOTE]
> IDE 中的指令文件仅用于 Copilot Chat 代码生成，不用于代码补全或下一步编辑建议。Copilot Chat、CLI 和云智能体会使用存储库级指令及带 `applyTo` frontmatter 的文件。Copilot 也支持 AGENTS.md 和 CLAUDE.md 等格式。

### 管理指令文件的最佳实践

- 将 `copilot-instructions.md` 用于项目简介、目录结构和全局规范。
- 用 `*.instructions.md` 为文件类型或任务提供具体说明。
- 使用清楚的自然语言，并提供代码示例。

浏览 [awesome-copilot][awesome-copilot] 可查找指令文件、自定义智能体和其他资源。

## 查看项目中的自定义指令文件

1. 打开 `.github/copilot-instructions.md`，查看项目简介、**Agent notes**、**Code standards**、**Scripts** 和 **Repository Structure**。
2. 浏览 `.github/instructions` 文件夹，了解 Astro、Drizzle 和测试等说明。
3. 打开 `.github/instructions/unit-tests.instructions.md`，查看 `applyTo` 字段如何匹配 `**/*.test.ts`。
4. 查看 `.github/instructions/drizzle.instructions.md` 及其指向其他指令和项目文件的链接。

## 创建分支

在 Codespace 终端中创建分支：

```bash
git checkout -b custom-instructions
```

## 更新指令前使用 Copilot Chat

在 Copilot Chat 中选择 **New Chat**，打开 `src/lib/publishers.ts`，选择 **Agent**，并发送：

```plaintext
Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
```

Copilot 通常会生成接收 `db` 客户端并返回类型化发行商数组的辅助函数。检查代码，留意它可能尚未添加 TSDoc 注释或文件头注释。

## 添加新的存储库规范

在 `.github/copilot-instructions.md` 中找到 **Code formatting requirements**，并在现有规范下方添加：

```markdown
- Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
- Before imports or any code, add a comment block to the file that explains its purpose.
```

保存后，在新的 Copilot Chat 会话中再次打开 `src/lib/publishers.ts`，发送与之前完全相同的提示词。检查新增的文件头注释和函数 TSDoc 是否准确。

## 提交指令并推送分支

1. 暂存并提交指令更新及辅助函数：

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

   如 `git status` 显示还有测试等相关文件，也一并暂存。
2. 推送分支：

   ```bash
   git push -u origin custom-instructions
   ```

## 创建并合并拉取请求

在 Copilot Chat 中选择 **Agent**，要求它查找与指令文件相关的议题，并从当前分支创建关联 PR。按提示授权 GitHub 操作；PR 创建后，要求 Copilot 将其合并到 `main` 并更新本地分支。

## 总结和下一步

你观察了 Copilot 如何读取项目指令、添加了全局规范，并将辅助函数基础和指令更新提交到 `main`。接下来在[智能体模式][next-lesson]中使用这些指令完成筛选功能。

## 资源

- [GitHub Copilot 自定义指令文件][instruction-files]
- [创建自定义指令的最佳实践][instructions-best-practices]
- [编写更有效 Copilot 自定义指令的 5 个技巧][copilot-instructions-five-tips]
- [Copilot 个人自定义指令][personal-instructions]
- [Awesome Copilot][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
[awesome-copilot]: https://github.com/github/awesome-copilot
