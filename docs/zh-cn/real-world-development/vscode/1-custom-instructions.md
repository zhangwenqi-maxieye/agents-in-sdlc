---
title: "练习 1 - 自定义指令（VS Code）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：先决条件][previous-lesson] · [下一课：代理模式 →][next-lesson]

使用生成式 AI 时，上下文至关重要。如果某项任务需要以特定方式完成，或者 Copilot 需要了解某些背景信息，就必须确保这些上下文能够被获取。向 Copilot 共享特定上下文有多种方式，其中最主要的是[指令文件][instruction-files]，用于提供代码生成方面的指导。

在本练习中，将完成以下内容：

- 了解项目特定的上下文、编码准则和文档标准如何通过存储库自定义指令和按路径限定范围的指令文件传达给 Copilot，
- 在*当前*指令下，生成筛选功能的第一个数据切片（publishers 辅助函数），
- 在 `.github/copilot-instructions.md` 中添加新的存储库级标准，
- 重新运行同一提示，观察生成的代码如何采用新标准，
- 将指令更新和筛选切片提交到 `main`，以便 Copilot 在下一个练习中使用更新后的指导。

> [!CAUTION]
> 生成的代码可能与设定的部分标准不一致，因为 Copilot 具有不确定性。本练习的重点是观察更新指令后行为变化的*趋势*，而不是要求输出逐字符一致。

## 指令文件

### 场景

与任何优秀的开发团队一样，Tailspin Toys 也有一套开发实践方面的准则和要求，包括：

- 数据层必须有单元测试。
- UI 应使用深色模式，并具有现代感。
- 代码文档应以 TSDoc 文档注释的形式添加。
- 每个文件开头应添加一段注释，说明该文件的用途。

通过使用指令文件，可以确保 Copilot 掌握正确的信息，按照上述实践完成任务。

### 自定义指令

自定义指令用于向 Copilot 提供上下文和偏好，使其更好地理解编码风格和需求。这项功能非常强大，可以引导 Copilot 给出更相关的建议和代码片段。可以指定偏好的编码约定、库，甚至希望在代码中包含的注释类型。既可以为整个存储库创建指令，也可以为特定类型的文件创建指令，以提供任务级别的上下文。

指令文件分为两种：

- `.github/copilot-instructions.md`：单个指令文件，存储库的**每次**请求都会将其发送给 Copilot。该文件应包含项目级信息，即与大多数聊天或 CLI 请求相关的上下文，例如所用的技术栈、正在构建内容的概述、最佳实践和其他全局指导。
- `.github/instructions/*.instructions.md`：可针对特定任务或文件类型创建。可以用它们提供特定语言（如 TypeScript 或 Astro）的准则，也可以用于创建 UI 组件或新的单元测试集等任务。

> [!NOTE]
> 在 IDE 中，指令文件仅用于 Copilot Chat 中的代码生成，不用于代码补全或下一处编辑建议。
>
> Copilot Chat、Copilot CLI 和 Copilot 云代理在生成代码时，会同时使用存储库级文件和 `*.instructions.md` 文件（带有 `applyTo` 前置元数据）。
>
> 此外，Copilot 还[支持使用其他标准的指令文件][custom-instructions-support]，包括 AGENTS.md 和 CLAUDE.md 文件。

### 管理指令文件的最佳实践

创建指令文件的完整讨论超出了本工作坊的范围，不过示例项目提供的示例展示了具有代表性的做法。概括来说：

- `copilot-instructions.md` 中的指令应聚焦于项目级指导，例如所构建内容的描述、项目结构和全局编码标准。
- 使用 `*.instructions.md` 文件为特定文件类型（单元测试、Astro 组件、数据层）或特定任务提供具体指令。
- 使用自然语言，保持指导清晰，并提供代码应当（和不应当）如何编写的示例。

创建指令文件没有唯一的方法，就像使用 AI 没有唯一的方法一样。通过实践可以找到最适合项目的做法。

> [!TIP]
> 每个使用 GitHub Copilot 的项目都应有一套完善的指令文件。浏览本项目中的指令文件时，会发现其中涵盖多种任务类型，包括 [UI 更新][ui-instructions]和 [Astro][astro-instructions]。
>
> Copilot 也可以帮助生成指令文件。不同界面的入口各不相同（例如 VS Code 中的 **Configure Chat → Generate Agent Instructions**，或 Copilot CLI 中的 `/init`），相关课程会在适当位置说明。
>
> 想要模板或起点？可以浏览 [awesome-copilot][awesome-copilot]，这个存储库收录了大量指令文件、自定义代理和其他资源。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## 浏览本项目中的自定义指令文件

花点时间阅读此存储库附带的指令文件：其中有一个核心的 `copilot-instructions.md`，以及一组针对各种任务的 `*.instructions.md` 文件。可以在编辑器或 GitHub 网页界面中打开它们。

1. 打开 `.github/copilot-instructions.md`。
2. 浏览该文件，留意其中对项目的简要描述，以及 **Agent notes**、**Code standards**、**Scripts** 和 **Repository Structure** 等部分。在 **Code standards** 下，留意嵌套的 **GitHub Actions Workflows** 指导。这些内容适用于与 Copilot 的所有交互。
3. 打开 `.github/instructions` 文件夹并浏览。可以看到其中有针对 Astro 文件、Drizzle 数据层、测试等的指令。
4. 打开 `.github/instructions/unit-tests.instructions.md`。留意顶部的 `applyTo` 字段，它设置了一个 glob（相对于存储库根目录），用于确定这些指令适用于哪些文件。此处，任何 TypeScript 测试文件（例如匹配 `**/*.test.ts` 的文件）都会匹配。
5. 留意专门针对本项目创建单元测试的指令。
6. 最后，打开 `.github/instructions/drizzle.instructions.md` 并滚动到底部。留意指向其他指令文件（如 `unit-tests.instructions.md`）和项目中现有文件的链接。这样可以将较大的指令集拆分为更小、可复用的文件，并在生成代码时让 Copilot 参考示例。（其中的路径是相对于指令文件而不是存储库根目录的。）

> [!NOTE]
> `copilot-instructions.md` 中的 **Code formatting requirements** 部分记录了项目的编码标准，但尚未要求在代码中添加文档。接下来的步骤会添加 TSDoc 文档注释和文件注释头的规则。

## 为更改创建分支

遵循最佳实践，为更改创建一个分支。

1. 返回上一练习中的 codespace。
2. 按 <kbd>Control</kbd>+<kbd>`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>`</kbd>（Windows/Linux）打开新终端。
3. 创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions
   ```

## 更新指令*之前*使用 Copilot Chat

> [!TIP]
> **打开 Copilot Chat**
>
> 开始下面的练习前，请返回 codespace，打开 Copilot Chat 面板，并选择 **New Chat** 开始一个全新的对话。每个练习使用的模式和模型各不相同，相关步骤会在需要时说明。

要了解自定义指令的影响，先在当前指令文件生效的情况下发送一个提示。稍后更新指令，并重新发送同一提示，对比差异。

1. 关闭之前练习中打开的所有编辑器标签页，使 Copilot 只获取需要的上下文。
2. 打开 `src/lib/publishers.ts`，让 Copilot 知道辅助函数应放在哪里。
3. 在 Chat 视图的代理下拉列表中选择 **Agent**，使 Copilot 可以应用文件更改。

   ![显示 Chat 视图中代理选择器的屏幕截图。](../../../_images/shared-chat-mode-selector.png)

4. 发送以下提示：

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot 会探索项目并应用代码更新，通常涉及辅助函数文件及其测试。
6. 留意建议的辅助函数是一个带类型的函数，以 `db` 客户端作为第一个参数，并返回带类型的 publishers 数组。这来自 `.github/instructions/drizzle.instructions.md` 中的数据层约定（该文件适用于 `src/lib/*.ts`）。
7. 留意建议的代码**缺少** TSDoc 文档注释和文件级注释头。

> [!CAUTION]
> 由于 Copilot 是概率性的，即使没有被要求，它也可能添加文档注释。如果出现这种情况也没关系，因为重点仍是更新指令后*一致性*的提升。

## 添加新的存储库标准

如前所述，`.github/copilot-instructions.md` 用于向 Copilot 提供项目级信息。接下来记录存储库的编码标准，以改进代码建议。

1. 重新打开 `.github/copilot-instructions.md`。
2. 找到 **Code formatting requirements** 部分，大约在第 27 行附近。留意它如何记录项目的编码标准，但尚无代码内文档的规则，这正是生成的辅助函数没有文档注释的原因。
3. 在现有标准的下方添加以下 Markdown 行，指示 Copilot 添加文件注释头和 TSDoc 文档注释：

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. 保存 `copilot-instructions.md`。

> [!TIP]
> 如上一课所示，指令文件既可以在存储库级别（`.github/copilot-instructions.md`）创建，用于全局指导，也可以创建为针对特定语言、文件类型或任务的 `*.instructions.md` 文件。存储库级文件适合存放刚添加的文档注释规则这类项目范围的标准。

## 重新运行提示并观察变化

1. 返回 Copilot Chat，选择 **New Chat** 清除缓冲区。
2. 点击回到 `src/lib/publishers.ts`，让 Copilot 聚焦于正确的文件。
3. 发送与之前**相同的提示**：

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 留意建议的文件现在以类似下面的注释块开头：

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. 留意建议的函数现在包含类似下面的 TSDoc 注释：

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

刚才已引导 Copilot 遵循新的项目标准，并将其应用到下一个练习将要使用的真实代码上。

## 提交指令并推送分支

指令文件与存储库中的任何资产一样，使用相同的源代码管理方式进行管理。因此，提交并将分支推送到存储库。

1. 按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）打开新的终端窗口。
2. 在终端中运行以下命令，确认指令更新和辅助函数更改均已存在：

   ```bash
   git status
   ```

3. 在终端中，暂存并提交指令更新，以及 Copilot 为辅助函数基础所更改的每个文件：

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # If git status shows additional supporting updates (for example tests), add those files too.
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. 在终端中，将分支推送到存储库：

   ```bash
   git push -u origin custom-instructions
   ```

## 创建并合并拉取请求

分支推送完成后，应创建一个拉取请求，并将其关联到积压工作中的文档标准 issue。这些操作可以手动完成，但 Copilot 可以使用项目中已连接的 GitHub 工具代为完成。接下来提示 Copilot 查找该 issue、创建关闭该 issue 的 PR，然后合并它。

> [!NOTE]
> 这是第一个让 Copilot 代为在 GitHub 上操作的练习。项目模板已将 GitHub 工具接入工作区，因此无需任何设置。Copilot 首次使用某个工具时，VS Code 可能会提示登录 GitHub，按提示允许即可。后续练习会介绍这种连接的工作原理（Model Context Protocol）。

1. 在 codespace 中打开 Copilot Chat。
2. 按 <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd>（Windows/Linux）打开 Copilot Chat 视图，并确保在代理选择器中选择了 **Agent**。
3. 让 Copilot 查找与更新指令文件相关的 issue，并基于当前分支创建一个 PR，说明其中既包含指令更新，也包含 publishers 辅助函数基础：

   ```
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot 会开始查找 issue 并创建 PR。
5. 当提示是否 **Allow** Copilot 代为执行 GitHub 操作时，检查命令，并根据情况选择 **Allow**。
6. PR 创建后，使用以下提示让 Copilot 合并 PR，并将分支切回 main：

   ```
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. 当提示是否 **Allow** Copilot 代为执行 GitHub 操作和运行 shell 命令时，检查命令，并根据情况选择 **Allow**。

现在，已在 GitHub Copilot 的帮助下创建并合并了一个拉取请求！

## 总结和后续步骤

已了解 Copilot 如何从本项目的指令文件中获取上下文，并在 VS Code 中使用 Copilot Chat 完成了以下操作：

- 发送代码生成提示，并观察 Copilot 在*现有*指令下的输出，
- 在 `.github/copilot-instructions.md` 中添加新的存储库级标准，
- 重新运行同一提示，观察建议的代码采用新标准，
- 将指令更新和辅助函数基础提交到 `main`，以便下一个练习在此基础上继续。

接下来，将在[代理模式][next-lesson]中运用这些指令，让 Copilot 在整个代码库中添加新功能。

## 资源

- [用于 GitHub Copilot 自定义的指令文件][instruction-files]
- [创建自定义指令的最佳实践][instructions-best-practices]
- [为 Copilot 编写更好自定义指令的 5 个技巧][copilot-instructions-five-tips]
- [GitHub Copilot 的个人自定义指令][personal-instructions]
- [Awesome Copilot：指令文件和其他资源的集合][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
