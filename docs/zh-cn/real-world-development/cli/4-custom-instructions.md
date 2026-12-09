---
title: "第 4 课 - 使用自定义指令引导 Copilot"
description: "查看存储库指令、添加文档规范，并将其应用于筛选代码。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

使用生成式 AI 时，上下文至关重要。如果任务有特定要求，应让 Copilot 获取相应指导。[指令文件][instruction-files]不仅说明要编写什么代码，也说明代码应如何组织。本课将查看 Copilot 使用的指令、添加文档规范并将其应用于筛选功能。

本课将学习如何：

- 查看存储库指令和按路径应用的指令文件如何为智能体提供上下文。
- 更新指令文件，确保遵循编码规范。
- 观察指令文件对代码生成的影响。

## 场景

Tailspin Toys 的开发规范包括：注释应说明目的和不明显的决策；`db/` 和 `src/lib/` 中导出的函数应使用 TSDoc/JSDoc 说明用途、参数和返回值；可复用 Astro 组件应说明 `Props` 接口；代码更改后应更新注释；现有格式和 lint 指南应继续适用。

## 指令文件

自定义指令可提供编码风格、库和注释偏好。可为整个存储库创建指令，也可针对特定文件类型创建指令：

- `.github/copilot-instructions.md`：每次请求都会使用的项目级指导。
- `.github/instructions/*.instructions.md`：适用于特定语言、文件类型或任务的指导。

> [!NOTE]
> 不同环境支持的其他指令格式可能不同。依赖特定格式前，请查看[自定义指令支持参考][custom-instructions-support]。

## 查看项目中的自定义指令

1. 返回 Codespace，在编辑器中打开 `.github/copilot-instructions.md`，查看项目简介及适用于所有请求的指导。
2. 浏览 `.github/instructions` 文件夹，查看 Astro、Drizzle 数据层、测试等说明。
3. 打开 `.github/instructions/unit-tests.instructions.md`，查看顶部 `applyTo` 字段如何指定适用文件。
4. 打开 `.github/instructions/drizzle.instructions.md`，查看它如何链接其他指令和项目文件。

Tailspin Toys 的团队规范还包括为 `db/` 和 `src/lib/` 中导出的函数添加 TSDoc/JSDoc 注释、为 Astro 组件说明 `Props`，并保持注释与代码一致。

## 更新指令文件以符合团队规范

1. 在 `.github/copilot-instructions.md` 中找到 **Code formatting guidance** 部分。
2. 添加以下规范：

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

3. 保存文件。之后 Copilot 会在新的对话中加载更新后的存储库指令。
4. 从存储库根目录恢复筛选会话：

   ```bash
   copilot --resume
   ```

5. 确认当前分支为 `game-filters-cli`，并提示 Copilot 按新规范更新已生成的代码：

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

6. 输入 `/diff`，检查 TypeScript 文件中的 TSDoc 注释是否准确。

## 总结和后续步骤

你查看了 Copilot 如何读取指令文件，更新了存储库规范，并将其应用于功能代码。下一步使用可复用的 [`quality-checks` 技能][next-lesson]运行 lint 和测试。

## 资源

- [为 Copilot CLI 添加自定义指令][instruction-files]
- [自定义指令支持][custom-instructions-support]
- [编写有效自定义指令的最佳实践][instructions-best-practices]
- [Awesome Copilot][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
