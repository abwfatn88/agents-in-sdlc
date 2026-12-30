---
title: "第 4 课 - 使用自定义指令引导 Copilot"
description: "探索存储库指令、添加文档标准，并将其应用于筛选功能代码。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

使用生成式 AI 时，上下文至关重要。如果任务需要按特定方式完成，就应向 Copilot 提供相应指导。[指令文件][instruction-files]不仅描述你想要什么代码，也描述代码应采用什么结构。现在筛选功能已经实现，你将探索 Copilot 使用的指令、添加文档标准，并将标准应用到代码中。

本课将：

- 探索存储库指令和按路径指定的指令文件如何传递给智能体；
- 更新指令文件，确保遵循编码标准；
- 了解指令文件如何影响代码。

## 场景

Tailspin Toys 和其他优秀的软件开发团队一样，有一套开发实践准则和要求，包括：

- 注释应说明意图和不明显的设计决策，而不是复述代码。
- `db/` 和 `src/lib/` 中导出的函数应使用 TSDoc/JSDoc 说明其用途、参数和返回值；如果存在可注入的 `db` 参数，也应予以说明。
- 可复用 Astro 组件应说明其 `Props` 约定；相关代码更改时，注释也应保持更新。
- 应保留现有格式和 lint 指导。

使用指令文件可以确保 Copilot 获得适当的信息，从而按照上述实践要求完成任务。

## 指令文件

自定义指令可向 Copilot 提供上下文和偏好设置，帮助它更好地理解你的编码风格和需求。借助这项功能，可以引导 Copilot 提供更相关的建议和代码片段。你可以指定偏好的编码约定、库，以及希望添加的注释类型。既可以为整个存储库创建指令，也可以为特定文件类型或任务创建指令。

指令文件分为两种：

- `.github/copilot-instructions.md`：针对存储库中**每个**请求发送给 Copilot 的单个指令文件。此文件应包含适用于大多数请求的项目级信息。
- `.github/instructions/*.instructions.md`：针对特定语言、文件类型或任务提供指导的指令文件。

> [!NOTE]
> 不同环境对其他指令格式的支持各不相同。使用某种格式前，请参阅[自定义指令支持参考][custom-instructions-support]。

## 探索本项目中的自定义指令文件

启动项目时，模板已经提供了一系列指令文件。先探索现有文件，再进行更改，观察其影响。

1. 返回 Codespace。
2. 在 Codespaces 编辑器中（不要在终端中）打开 `.github/copilot-instructions.md`。
3. 浏览项目简介和编码指导。此文件中的指令适用于 Copilot 在此存储库中的每次交互。
4. 打开 `.github/instructions` 文件夹并查看其中的文件。这里包含 Astro 文件、Drizzle 数据层、测试等方面的指令。
5. 打开 `.github/instructions/unit-tests.instructions.md`。注意顶部的 `applyTo` 字段，它使用 glob 指定指令适用的文件。
6. 打开 `.github/instructions/drizzle.instructions.md`，查看其中指向其他指令文件和项目现有文件的链接。这样可以将大型指令集拆分成小型可复用文件，并指向 Copilot 可参考的示例。

## 更新指令文件以符合团队指导

现有文件是一个良好的起点，但仍有不足。修改核心 `copilot-instructions.md` 文件，确保为新生成的 TypeScript 添加 TSDoc 注释。

1. 在 `.github/copilot-instructions.md` 中找到 **Code formatting guidance** 部分，通常位于第 35 行附近。
2. 将以下内容作为该部分最后一项添加：

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

文件会自动保存！

## 使用更新后的指导

Copilot CLI 会在对话开始时加载存储库指令。保存更新后的指令后，退出并恢复筛选对话，以便 Copilot 在保留功能上下文的同时加载新指导。

1. 如果筛选对话仍处于打开状态，输入 `/exit` 关闭它。Copilot CLI 会自动保存对话。
2. 在 `game-filters-cli` 分支上的存储库根目录中，恢复已保存的对话：

   ```bash
   copilot --resume
   ```

   如果系统提示，请选择筛选对话，并确认当前检出的是 `game-filters-cli` 分支。
3. 请求 Copilot 应用更新后的指导：

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. 输入 `/diff` 并查看更改的 TypeScript 文件。注意新生成的 TSDoc 注释，并确认其准确说明代码。

## 总结与下一步

你了解了 Copilot CLI 如何从指令文件获取上下文，并将新标准应用到功能代码中。具体来说，你：

- 探索了存储库指令和按路径指定的指令文件如何传递给智能体；
- 更新了指令文件，确保遵循编码标准；
- 了解了指令文件对代码的影响。

接下来，[自定义并运行可复用的 quality-checks 技能][next-lesson]，确保持续运行 lint 和测试。

## 资源

- [为 Copilot CLI 添加自定义指令][instruction-files]
- [自定义指令支持][custom-instructions-support]
- [创建自定义指令的最佳实践][instructions-best-practices]
- [Awesome Copilot — 指令文件及其他资源合集][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
