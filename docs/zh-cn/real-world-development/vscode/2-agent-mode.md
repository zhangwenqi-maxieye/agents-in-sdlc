---
title: "练习 2 - 使用 Copilot 代理模式添加新功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

即使是对应用程序最简单的更新，通常也需要修改多个文件，并执行运行测试等操作。作为开发者，工作流程通常是找出所有需要修改的文件、进行更改、运行测试、调试、找出遗漏的文件、再次更新……如此循环往复。

这正是 Copilot 代理模式的用武之地。

Copilot 代理模式旨在 IDE 中更自主地工作。它的行为方式与开发者类似：先探索现有的项目结构，执行必要的更新，运行测试等任务，并自动修复发现的错误。接下来了解如何使用代理模式为网站引入新功能。

> [!NOTE]
> 虽然名称相近，但代理模式和云代理面向两种不同的体验。代理模式在 IDE 中执行任务，反馈周期短，便于交互。云代理则被设计为结对程序员，像团队成员一样异步工作，通过 issue 和拉取请求与用户互动。

在本练习中，将了解：

- Copilot 代理模式如何探索项目、识别相关文件并进行协调一致的更改。
- GitHub Copilot 代理模式如何跨 UI 和数据层实现新功能。
- 如何在合并到代码库之前，审阅 Copilot 代理模式生成的更改和测试。

## 场景

随着游戏列表不断增长，需要让用户可以按类别和发行商筛选。上一练习已添加了 publishers 辅助函数，现在将使用 Copilot 代理模式完成其余的数据层、UI 和测试工作。

## 运行 Tailspin Toys 网站

在进行任何更改之前，先浏览 Tailspin Toys 网站，了解其当前功能。

该网站是一个以开发者为主题的桌游众筹平台，允许用户列出游戏并显示游戏详情。网站是单个 Astro 应用，在构建时将页面渲染为静态 HTML。页面通过 Drizzle ORM 在其前置元数据中直接查询本地 SQLite 数据库，没有单独的后端 API，也没有客户端 UI 框架。可复用的数据访问辅助函数位于 `src/lib/`，所有交互功能均通过使用标准 DOM API 的小型、限定范围的 Astro `<script>` 添加。

### 启动网站

为了方便运行网站，项目提供了 `npm run dev` 任务，用于启动单个 Astro 开发服务器。可在 GitHub Codespace 中按以下步骤运行：

1. 返回 codespace。上一练习完成后，应已回到 `main`。
2. 按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）在 Codespace 中打开新的终端窗口。
3. 为本次筛选工作创建并切换到新分支：

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 运行以下命令启动网站：

   ```bash
   npm run dev
   ```

   Astro 开发服务器就绪后，应会看到显示 URL 的横幅，类似于：

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> 如果弹出对话框，提示在浏览器窗口中打开 `http://localhost:4321`，请选择 **x** 将其关闭。

5. 按住 <kbd>Command</kbd>（Mac）或 <kbd>Ctrl</kbd>（Windows/Linux），并选择终端中的 Astro 服务器地址 `http://localhost:4321`，打开网站。

> [!NOTE]
> 使用 codespace 时，在 Codespace 终端中选择 localhost URL 链接，会自动重定向到 `https://<your-codespace-name>-4321.app.github.dev/`。这是通往 codespace 的专用隧道，codespace 现在正托管着这个 Web 服务器。

### 浏览网站

网站运行后，可以浏览其功能。网站的主要功能包括：

- **主页**：显示桌游列表，包括标题、图片和描述。
- **游戏详情页**：选择某个游戏后，会进入详情页，其中包含该游戏的更多信息，包括标题、描述、发行商和类别。

## 使用 Copilot 浏览积压工作

> [!TIP]
> **打开 Copilot Chat**
>
> 开始下面的练习前，请返回 codespace，打开 Copilot Chat 面板，并选择 **New Chat** 开始一个全新的对话。每个练习使用的模式和模型各不相同，相关步骤会在需要时说明。

网站的初始实现已经可用，但还需要添加新功能来增强它。先从查看积压工作开始。通过模板设置项目时，系统已自动创建了一组 issue 作为积压工作，请让 GitHub Copilot 显示这些条目。

1. 在 Chat 视图的代理下拉列表中选择 **Agent**。**Agent** 代理会自主规划并跨文件实施更改、运行终端命令并调用工具。

   ![显示 Chat 视图中代理选择器的屏幕截图。](../../../_images/shared-chat-mode-selector.png)

2. 在可用模型列表中选择 **Claude Sonnet 4.5**。

> [!CAUTION]
> 本工作坊的作者并不偏好某一种模型。构建本工作坊时使用的是 Claude Sonnet 4.5，因此在说明中采用了该模型，希望获得的代码建议相对一致，以保证良好的体验。然而，由于 LLM 是概率性的，收到的建议可能与工作坊中的描述不同，这是完全正常且在意料之中的。

> [!NOTE]
> 由于 LLM 的概率性，Copilot 可能使用不同的 MCP 命令，但仍应能完成任务。

3. 向 Copilot 发送以下提示，询问积压的 issue：

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```
4. 选择 **Continue** 运行命令，列出所有 issue。
5. 查看生成的 issue 列表。

留意 Copilot 甚至已根据它认为对用户最有用的程度，为各条目排定了优先级。

## 查看指令文件

在启动代理生成代码之前，先查看将为 Copilot 的工作提供上下文的指令文件。将使用[用户界面 (UI)](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md)文件，其中包含如何为网站添加功能的上下文。

1. 在 codespace 中，打开 `.github/instructions/ui.instructions.md`。
2. 留意关于如何添加功能的整体指导，包括：
   - 架构概述。
   - 组件设计、可测试性和无障碍方面的原则。
   - 指向各类文件专用指令文件的链接，包括：
     - Astro
     - Tailwind CSS
     - Drizzle

> [!TIP]
> 指令文件既可以引用其他指令文件，也可以引用项目中的文件，路径相对于指令文件所在的位置。这样可以实现复用，将复杂的指令拆分为更易管理的小块，并提供示例和模板。

## 实现筛选功能

要完成筛选，至少需要对应用程序进行三项独立的更新：

- 在数据层（`src/lib/`）中添加或完善其余的筛选逻辑
- 添加或更新筛选行为的测试
- 更新游戏列表页面，引入筛选 UI

此外，合并到代码库之前，测试必须运行并通过。Copilot 代理模式可以代为完成这些任务。现在来添加该功能。

1. 可以在当前与 Copilot 的对话中继续，也可以选择 **New Chat** 开始新对话。
2. 依次选择 **Add Context**、**Instructions** 和 **ui** 作为指令文件。

   ![显示选择 UI 指令文件示例的屏幕截图](../../../_images/ex3-select-instructions-file.png)

3. 确保 Chat 视图的代理下拉列表中仍选择了 **Agent**。

   ![显示 Chat 视图中代理选择器的屏幕截图。](../../../_images/shared-chat-mode-selector.png)

4. 确保模型仍选择 **Claude Sonnet 4.5**。
5. 使用以下提示，让 Copilot 根据积压工作中的相关 issue 实现该功能：

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. 观察 Copilot 首先探索项目，找到与目标功能相关的文件。应能看到它找到了数据层辅助函数、UI 以及测试，随后开始修改文件并运行测试。

   ![显示 Copilot 探索项目文件的屏幕截图](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> 会看到 Copilot 执行多项任务，例如探索项目、修改文件和运行测试。根据任务和代码库的复杂程度，可能需要几分钟。在此过程中，代码编辑器中可能会出现 **Keep** 和 **Undo** 按钮。Copilot 完成后，会针对所有更改提供一个 **Keep** 或 **Undo**，因此工作进行期间无需选择它们。

7. 根据 Copilot 的提示，选择 **Continue** 运行测试。

   ![显示 Copilot Chat 窗格中对话框的屏幕截图，对话框请用户确认是否同意运行测试](../../../_images/ex3-agent-mode-run-tests.png)

8. 过程中可能会出现一些停顿，甚至看到部分测试失败。这没有问题。Copilot 会在代码生成和测试之间来回切换，直到完成任务且未检测到任何错误。

   ![显示 Copilot 代理模式完整聊天会话的屏幕截图](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 检查生成的代码是否存在潜在问题。

> [!CAUTION]
> 请记住，审阅 Copilot 或任何 AI 工具生成的代码始终很重要。

10. 返回运行网站的浏览器，体验新功能。
11. 确认一切正常并审阅代码后，在 Copilot Chat 窗口中选择 **Keep**。

## 总结和后续步骤

恭喜！在本练习中，已了解如何使用 GitHub Copilot 代理模式为 Tailspin Toys 网站添加新功能。已了解：

- GitHub Copilot 代理模式如何跨 UI 和数据层实现新功能。
- Copilot 代理模式如何探索项目、识别相关文件并进行协调一致的更改。
- 如何在合并到代码库之前，审阅 Copilot 代理模式生成的更改和测试。

接下来，[使用 Playwright MCP 服务器测试功能][next-lesson]，并为其创建拉取请求。

### 附加探索练习：实现分页

随着游戏列表不断增长，将需要启用分页。运用在本练习中学到的技能，提示 Copilot 更新网站以实现分页。代码方面的一些考虑因素包括：

- 遵循现有的最佳实践，包括使用现有的指令文件。
- 考虑希望如何实现分页，是允许用户选择页面大小，还是将其硬编码。
- 创建提示时，为 Copilot 提供必要的指导，使其按期望的方式实现。
- 可能需要与 GitHub Copilot 多次迭代，提出更改并提供上下文。这是使用 Copilot 的正常流程。

## 资源

- [Copilot 的询问、编辑和代理模式：功能与适用场景][choose-mode]
- [VS Code 中的代理模式][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
