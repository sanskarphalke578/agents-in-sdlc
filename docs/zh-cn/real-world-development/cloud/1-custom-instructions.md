---
title: "练习 1 - 自定义指令（云智能体）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：先决条件][previous-lesson] · [下一课：Copilot 云智能体 →][next-lesson]

使用生成式 AI 时，上下文至关重要。如果任务需要采用特定方式完成，或 Copilot 需要了解一些背景信息，就应确保它能访问这些信息。[指令文件][instruction-files]可以提供相关指导，让 Copilot 不仅了解要做什么，也了解应如何完成。

本练习将学习如何：

- 通过存储库自定义指令和按路径应用的指令文件，为 Copilot 提供项目上下文、编码规范和文档要求。
- 在 `.github/copilot-instructions.md` 中添加新的全局规范。

> [!NOTE]
> 与 VS Code 和 CLI 练习不同，这里不会并排比较更新前后的提示词效果。Copilot 云智能体会异步处理 GitHub 议题，因此难以实时比较。稍后审查它生成的拉取请求时，可以看到指令文件的影响。

## 指令文件

### 场景

Tailspin Toys 制定了一些开发规范和要求：

- 数据层必须有单元测试。
- UI 应采用暗色模式并具有现代风格。
- 应使用 TSDoc 文档注释记录代码。
- 每个文件开头都应有一段说明文件用途的注释。

使用指令文件为 Copilot 提供这些信息，帮助它按团队规范完成任务。

### 自定义指令

自定义指令为 Copilot 提供上下文和偏好，帮助它了解编码风格和要求。你可以指定编码规范、库以及注释风格等偏好。指令既可以应用于整个存储库，也可以应用于特定文件类型或任务。

有两类指令文件：

- `.github/copilot-instructions.md`：每次针对该存储库的请求都会发送此文件。它应包含适用于大多数请求的项目级信息。
- `.github/instructions/*.instructions.md`：可为特定任务或文件类型提供指导，例如 TypeScript、Astro、UI 组件或单元测试。

> [!NOTE]
> 在 IDE 中，指令文件仅用于 Copilot Chat 的代码生成，不用于代码补全或下一步编辑建议。
>
> Copilot Chat、Copilot CLI 和 Copilot 云智能体在生成代码时，都会使用存储库级指令和带有 `applyTo` frontmatter 的 `*.instructions.md` 文件。
>
> Copilot 还支持其他标准的指令文件，包括 AGENTS.md 和 CLAUDE.md。

### 管理指令文件的最佳实践

- 将 `copilot-instructions.md` 限定为项目级指导，例如项目说明、目录结构和全局编码规范。
- 使用 `*.instructions.md` 为文件类型或具体任务编写专门说明。
- 使用自然语言，保持说明清楚，并提供正反示例。

创建指令文件没有唯一正确的方法。通过实践找到适合项目的做法。

> [!TIP]
> 每个使用 GitHub Copilot 的项目都应有完善的指令文件。项目中包含 [UI 更新][ui-instructions]和 [Astro][astro-instructions]等说明。
>
> Copilot 也可以帮助生成指令文件。不同产品界面的操作不同，例如 VS Code 中的 **Configure Chat → Generate Agent Instructions**，或 Copilot CLI 中的 `/init`。
>
> 如需模板或起点，可浏览包含指令文件、自定义智能体和其他资源的 [awesome-copilot][awesome-copilot]。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## 查看项目中的自定义指令文件

阅读存储库已有的指令文件：一个核心 `copilot-instructions.md` 文件，以及一组针对不同任务的 `*.instructions.md` 文件。可在编辑器或 GitHub 网页界面中打开这些文件。

1. 打开 `.github/copilot-instructions.md`。
2. 查看项目简介以及 **Agent notes**、**Code standards**、**Scripts** 和 **Repository Structure** 等部分。**Code standards** 下还有 **GitHub Actions Workflows** 说明。这些内容适用于 Copilot 在此存储库中的所有交互。
3. 浏览 `.github/instructions` 文件夹，其中包含 Astro、Drizzle 数据层、测试等说明。
4. 打开 `.github/instructions/unit-tests.instructions.md`。查看顶部的 `applyTo` 字段，它定义了相对于存储库根目录的 glob。此处匹配 TypeScript 测试文件，例如 `**/*.test.ts`。
5. 阅读项目的单元测试说明。
6. 打开 `.github/instructions/drizzle.instructions.md` 并查看末尾。注意其中指向其他指令文件（如 `unit-tests.instructions.md`）和项目文件的链接。这样可以拆分并复用较大的指令集，也可以让 Copilot 参考现有示例。这里的路径相对于指令文件所在位置，而非存储库根目录。

> [!NOTE]
> `copilot-instructions.md` 中的 **Code formatting requirements** 部分记录了项目规范，但尚未要求代码内文档。接下来将添加 TSDoc 注释和文件头注释规范。

## 添加新的存储库规范

接下来，添加一条项目级规范，要求使用 TSDoc 文档注释和文件头注释。后续练习中，云智能体会在处理议题时读取这条规范。

先创建分支：

1. 在 Codespace 终端中创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions-cloud
   ```

2. 重新打开 `.github/copilot-instructions.md`。
3. 找到大约位于第 27 行的 **Code formatting requirements** 部分。当前规范尚未要求代码内文档。
4. 在现有规范下方添加以下内容：

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

5. 保存 `copilot-instructions.md`。

> [!TIP]
> 存储库级 `.github/copilot-instructions.md` 适合记录项目通用规范；`*.instructions.md` 则适合语言、文件类型或任务专属指导。TSDoc 注释规范适用于整个项目，因此应放在存储库级文件中。

## 提交、推送并合并指令更新

云智能体会读取议题目标分支中的指令。下一课中，分配给 Copilot 的议题将以 `main` 为基础创建分支，因此必须先将指令更新合并到 `main`。

1. 暂存并提交更改：

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. 推送分支：

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. 在 github.com 上创建从 `custom-instructions-cloud` 合并到 `main` 的拉取请求，并合并该请求。

> [!TIP]
> 如果希望直接在 `main` 上操作，也可以跳过分支步骤并直接提交。本练习保留分支流程，是为了模拟真实项目中的工作方式。

## 总结和下一步

你了解了 Copilot 如何读取项目指令，并在 `.github/copilot-instructions.md` 中添加了新的全局规范。后续练习中，可以观察这项规范对云智能体生成的拉取请求产生的影响。

接下来，将[第一个议题分配给 Copilot 云智能体][next-lesson]。

## 资源

- [GitHub Copilot 自定义指令文件][instruction-files]
- [创建自定义指令的最佳实践][instructions-best-practices]
- [编写更有效 Copilot 自定义指令的 5 个技巧][copilot-instructions-five-tips]
- [awesome-copilot：指令文件及其他资源][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
