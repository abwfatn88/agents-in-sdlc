---
title: "练习 2 - 使用 Copilot 代理模式添加功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

即使是最简单的应用更新，通常也需要修改多个文件并执行一些操作，例如运行测试。开发人员的典型工作流是找到所有相关文件、进行更改、运行测试、调试、发现遗漏的文件、再次修改……如此循环。

Copilot 代理模式正是为此而设计的。

Copilot 代理模式可以在 IDE 中更自主地工作。它的行为类似开发人员：先探索现有项目结构，再进行所需更新、运行测试等任务，并自动修复发现的问题。接下来，我们将了解如何使用代理模式为网站添加新功能。

> [!NOTE]
> 尽管名称相似，代理模式和云智能体提供的是两种不同体验。代理模式在 IDE 中执行任务，可快速获得反馈并进行交互。云智能体则像团队成员一样异步工作，通过议题和拉取请求与你协作。

本练习将介绍：

- Copilot 代理模式如何探索项目、查找相关文件并协调更改；
- GitHub Copilot 代理模式如何跨 UI 和数据层实现新功能；
- 合并到代码库前，如何审查 Copilot 代理模式生成的更改和测试。

## 场景

随着游戏列表不断增加，你希望用户可以按类别和发行商筛选游戏。上一练习已添加发行商辅助函数；现在将使用 Copilot 代理模式完成剩余的数据层、UI 和测试工作。

## 运行 Tailspin Toys 网站

修改前先探索 Tailspin Toys 网站，了解当前功能。

该网站是一个带开发者主题的桌游众筹平台，用户可以浏览游戏列表和详情。网站是单个 Astro 应用，在构建时将页面渲染为静态 HTML。页面通过 Drizzle ORM 在 frontmatter 中直接查询本地 SQLite 数据库，不使用独立后端 API 或客户端 UI 框架。可复用的数据访问辅助函数位于 `src/lib/` 中，交互功能则通过使用标准 DOM API 的小型 Astro `<script>` 实现。

### 启动网站

项目提供了 `npm run dev` 任务，可启动单个 Astro 开发服务器。在 GitHub Codespace 中按以下步骤运行：

1. 返回 codespace。上一练习结束后，你应该已切回 `main`。
2. 在 Codespace 中按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）打开新终端。
3. 为筛选功能创建并切换到新分支：

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 运行以下命令启动网站：

   ```bash
   npm run dev
   ```

   Astro 开发服务器就绪后，会显示类似以下内容的横幅，告知网站 URL：

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> 如果出现提示框，询问是否打开 `http://localhost:4321` 的浏览器窗口，请选择 **x** 将其关闭。

5. 在终端中按住 <kbd>Command</kbd>（Mac）或 <kbd>Ctrl</kbd>（Windows/Linux），然后选择 Astro 服务器地址 `http://localhost:4321`，打开网站。

> [!NOTE]
> 在 codespace 中选择终端里的 localhost URL 时，系统会自动将其重定向到 `https://<your-codespace-name>-4321.app.github.dev/`。这是指向 codespace 的专用隧道，现在网站服务器由 codespace 托管！

### 浏览网站

网站运行后，可以探索其功能。主要功能包括：

- **主页**：显示桌游列表，包括名称、图片和说明。
- **游戏详情页**：选择游戏后，会打开详情页面，显示更多信息，包括游戏名称、说明、发行商和类别。

## 使用 Copilot 探索待办事项

> [!TIP]
> **打开 Copilot Chat**
>
> 开始以下练习前，返回 codespace，打开 Copilot Chat 面板并选择 **New Chat**，开始一个全新的对话。不同练习使用的模式和模型可能不同；各步骤会在相关位置说明。

网站的初始实现已经可以正常工作，但我们希望添加新功能。先查看待办事项列表。通过模板设置项目时，系统已自动创建议题；请 GitHub Copilot 显示这些议题。

1. 在 Chat 视图的智能体下拉菜单中选择 **Agent**。**Agent** 智能体会自主规划和实现跨文件更改、运行终端命令并调用工具。

   ![Chat 视图中智能体选择器的截图。](../../../_images/shared-chat-mode-selector.png)

2. 从可用模型列表中选择 **Claude Sonnet 4.5**。

> [!CAUTION]
> 本研讨会的作者并未表示偏好某个模型。编写本研讨会时使用的是 Claude Sonnet 4.5，因此将它列入说明，希望尽可能保持代码建议一致，提供良好体验。不过，大型语言模型 (LLM) 的行为具有非确定性，你可能会看到与本研讨会示例不同的建议。这完全正常，符合预期。

> [!NOTE]
> 由于 LLM 的行为具有非确定性，Copilot 可能会使用不同的 MCP 命令，但仍应能完成任务。

3. 向 Copilot 发送以下提示词，询问议题待办事项：

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. 选择 **Continue**，允许它运行命令并列出所有议题。
5. 查看生成的议题列表。

注意 Copilot 还会根据它认为对用户最有帮助的程度为议题排序。

## 查看指令文件

让智能体生成代码前，先查看用于向 Copilot 提供上下文的指令文件。我们将使用[用户界面 (UI) 指令文件](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md)，其中介绍了如何为网站添加功能。

1. 在 codespace 中打开 `.github/instructions/ui.instructions.md`。
2. 查看其中关于如何添加功能的总体指导，包括：
   - 架构概述；
   - 组件设计、可测试性和无障碍原则；
   - 指向多种文件类型专属指令文件的链接，包括：
     - Astro；
     - Tailwind CSS；
     - Drizzle。

> [!TIP]
> 指令文件可以引用其他指令文件和项目文件。路径相对于指令文件所在位置，因此可以复用内容、拆分复杂指令，并提供示例和模板。

## 实现筛选功能

完成筛选功能至少需要对应用进行三项独立更新：

- 在数据层 (`src/lib/`) 添加或完善剩余筛选逻辑；
- 为筛选行为添加或更新测试；
- 更新游戏列表页面，加入筛选 UI。

此外，合并到代码库前必须运行并通过测试。Copilot 代理模式可以替你完成这些任务！现在开始添加功能。

1. 可以继续当前 Copilot 对话，也可以选择 **New Chat** 开始新对话。
2. 选择 **Add Context**、**Instructions** 和 **ui** 指令文件。

   ![选择 UI 指令文件的示例截图](../../../_images/ex3-select-instructions-file.png)

3. 确认 Chat 视图的智能体下拉菜单中仍然选择了 **Agent**。

   ![Chat 视图中智能体选择器的截图。](../../../_images/shared-chat-mode-selector.png)

4. 确认模型仍为 **Claude Sonnet 4.5**。
5. 使用以下提示词，要求 Copilot 根据待办事项列表中的相关议题实现功能：

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. 观察 Copilot 如何先探索项目并查找与目标功能相关的文件。它应该能找到数据层辅助函数、UI 和测试，然后开始修改文件并运行测试。

   ![Copilot 探索项目文件的截图](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot 会执行多个任务，例如探索项目、修改文件和运行测试。根据任务和代码库的复杂程度，这可能需要几分钟。过程中，代码编辑器中可能会出现 **Keep** 和 **Undo** 按钮。Copilot 完成后，所有更改旁都会显示 **Keep** 或 **Undo**，因此工作尚未结束时无需选择它们。

7. Copilot 提示时，选择 **Continue** 运行测试。

   ![Copilot Chat 窗格中提示用户确认运行测试的对话框截图](../../../_images/ex3-agent-mode-run-tests.png)

8. 过程中可能会暂停，也可能看到部分测试失败。这没有问题！Copilot 会在生成代码和运行测试之间反复迭代，直到完成任务并且未检测到错误。

   ![完整的 Copilot 代理模式 Chat 会话截图](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 检查生成的代码，查找潜在问题。

> [!CAUTION]
> 请记住，始终需要审查 Copilot 或其他 AI 工具生成的代码。

10. 返回正在运行网站的浏览器，探索新功能！
11. 确认功能正常并审查代码后，在 Copilot Chat 窗口中选择 **Keep**。

## 总结与下一步

恭喜！本练习介绍了如何使用 GitHub Copilot 代理模式为 Tailspin Toys 网站添加新功能。你学会了：

- 使用 GitHub Copilot 代理模式跨 UI 和数据层实现新功能；
- 使用 Copilot 代理模式探索项目、查找相关文件并协调更改；
- 合并到代码库前审查 Copilot 代理模式生成的更改和测试。

接下来，使用 [Playwright MCP 服务器测试功能][next-lesson]，并为该功能创建拉取请求。

### 加分探索练习 — 实现分页

游戏列表不断增加，因此之后需要支持分页。使用本练习中学到的技能，提示 Copilot 更新网站并实现分页。可以考虑以下代码设计：

- 遵循现有最佳实践，包括使用现有指令文件；
- 考虑分页的实现方式，例如允许用户选择每页大小，或使用固定值；
- 编写提示词时提供必要指导，让 Copilot 按照预期实现功能；
- 可能需要与 GitHub Copilot 多次迭代，请求更改并补充上下文。这是与 Copilot 协作的正常方式！

## 资源

- [Copilot 的 ask、edit 和 agent 模式：功能及适用场景][choose-mode]
- [VS Code 中的代理模式][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
