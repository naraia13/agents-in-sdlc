---
title: "第 4 课 - 使用自定义指令引导 Copilot"
description: "查看存储库指令、添加文档标准，并将其应用于筛选功能代码。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

使用生成式 AI 时，上下文至关重要。如果任务需要以特定方式完成，就应向 Copilot 提供相应指导。[指令文件][instruction-files]不仅描述想要什么代码，也说明代码应如何组织。现在筛选功能已经完成，可以查看 Copilot 使用的指令、添加文档标准并将其应用于代码。

本课将：

- 了解存储库指令和按路径限定范围的指令文件如何传递给智能体；
- 更新指令文件，确保遵循编码标准；
- 观察指令文件对代码的影响。

## 场景

和优秀的开发团队一样，Tailspin Toys 也有一套开发实践准则和要求：

- 注释应解释意图和不明显的决定，而不是复述代码；
- `db/` 和 `src/lib/` 中导出的函数应使用 TSDoc/JSDoc 说明用途、参数和返回值（包括适用时注入的 `db` 参数）；
- 可复用的 Astro 组件应说明其 `Props` 契约，相关代码更改时也应更新注释；
- 保留现有格式和 lint 指南。

通过指令文件，可以确保 Copilot 了解这些实践要求并据此完成任务。

## 指令文件

自定义指令可以向 Copilot 提供上下文和偏好，帮助它理解编码风格和需求。可以指定偏好的编码约定、库，甚至希望包含的注释类型。既可以为整个存储库创建指令，也可以为特定文件类型创建指令，为任务提供上下文。

指令文件分为两类：

- `.github/copilot-instructions.md` 是单个存储库级指令文件，会随该存储库的**每个**请求发送给 Copilot。此文件应包含适用于大多数 Copilot 请求的项目级信息。
- `.github/instructions/*.instructions.md` 文件可为特定语言、文件类型或任务提供指导。

> [!NOTE]
> 不同环境对其他指令格式的支持情况不同。依赖特定格式前，请参阅[自定义指令支持参考][custom-instructions-support]。

## 浏览本项目中的自定义指令文件

初始项目已经包含一组指令文件。先浏览现有内容，再进行修改，以了解其影响。

1. 返回 Codespace。
2. 在 Codespaces 编辑器（不是终端）中打开 `.github/copilot-instructions.md`。
3. 浏览文件，留意项目简介和编码指导。这些说明适用于与此存储库中的 Copilot 进行的每次交互。
4. 打开 `.github/instructions` 文件夹并浏览其中的文件。这里有适用于 Astro 文件、Drizzle 数据层、测试等内容的说明。
5. 打开 `.github/instructions/unit-tests.instructions.md`。留意顶部的 `applyTo` 字段，它设置了决定适用文件的 glob。
6. 打开 `.github/instructions/drizzle.instructions.md`，查看它指向其他指令文件和项目现有文件的链接。这样可以将较大的指令集拆分成更小、可复用的文件，并为 Copilot 指出可遵循的示例。

## 更新指令文件以符合团队指导

现有文件已经是很好的起点，但仍有缺失。现在修改核心 `copilot-instructions.md` 文件，确保新生成的 TypeScript 中包含 TSDoc 注释。

1. 在 `.github/copilot-instructions.md` 中找到 **Code formatting guidance** 部分，应该在第 35 行附近。
2. 在该部分的最后添加以下项目符号：

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

文件会自动保存。

## 使用更新后的指导

Copilot CLI 会在每次新建对话时加载存储库指令。保存更新后的指令后，退出并恢复筛选对话，以便在保留功能上下文的同时加载新指导。

1. 如果筛选对话仍处于打开状态，输入 `/exit` 关闭。Copilot CLI 会自动保存对话。
2. 在存储库根目录的 `game-filters-cli` 分支中恢复已保存的对话：

   ```bash
   copilot --resume
   ```

   如果系统提示，请选择筛选对话，并确认当前检出的是 `game-filters-cli` 分支。
3. 让 Copilot 应用更新后的指导：

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. 输入 `/diff` 并查看已更改的 TypeScript 文件。留意新生成的 TSDoc 注释，并确认它们准确说明了代码。

## 总结和后续步骤

你已了解 Copilot CLI 如何读取指令文件中的上下文，并将新标准应用于功能代码。具体来说，你：

- 查看了存储库指令和按路径限定范围的指令文件如何传递给智能体；
- 更新指令文件以确保遵循编码标准；
- 观察了指令文件对代码的影响。

下一步将[自定义并运行可复用的 quality-checks 技能][next-lesson]，确保一致地运行 lint 和测试。

## 资源

- [为 Copilot CLI 添加自定义指令][instruction-files]
- [自定义指令支持][custom-instructions-support]
- [创建自定义指令的最佳实践][instructions-best-practices]
- [Awesome Copilot——指令文件及其他资源集合][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
