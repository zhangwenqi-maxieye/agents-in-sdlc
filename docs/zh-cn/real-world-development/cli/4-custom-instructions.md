---
title: "第 4 课 - 使用自定义说明引导 Copilot"
description: "了解存储库说明，添加文档标准，并将其应用到筛选代码中。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

使用生成式 AI 时，上下文至关重要。如果某项任务需要按特定方式完成，就应让 Copilot 获得这方面的指导。[说明文件][instruction-files]不仅描述想要*什么*代码，也描述代码应当*如何*组织。筛选功能已经构建完成，接下来了解 Copilot 使用的说明，添加文档标准，并将其应用到代码中。

本课将：

- 了解存储库说明和按路径限定范围的说明文件如何传达给智能体。
- 更新说明文件，确保遵循编码标准。
- 观察说明文件对代码的影响。

## 场景

和所有优秀的开发团队一样，Tailspin Toys 也有一套开发实践准则和要求，包括：

- 注释应说明意图和不易看出的决策，而不是复述代码。
- `db/` 和 `src/lib/` 中导出的函数，应使用 TSDoc/JSDoc 记录其用途、参数和返回值，其中包括可注入的 `db` 参数（如有）。
- 可复用的 Astro 组件应记录其 `Props` 约定，并且在相关代码变更时保持注释为最新。
- 保留现有的格式和 lint 指导。

通过使用说明文件，可以确保 Copilot 拥有正确的信息，从而按照上述实践要求完成任务。

## 说明文件

自定义说明可用于向 Copilot 提供上下文和偏好，帮助它更好地理解编码风格和需求。这是一项非常强大的功能，能够引导 Copilot 给出更相关的建议和代码片段。可以指定偏好的编码约定、库，甚至希望包含的注释类型。既可以为整个存储库创建说明，也可以为特定文件类型创建说明，以提供任务级上下文。

说明文件分为两类：

- `.github/copilot-instructions.md`：针对存储库的**每次**请求都会发送给 Copilot 的单一说明文件。该文件应包含与大多数请求相关的项目级信息。
- `.github/instructions/*.instructions.md`：为特定语言、文件类型或任务提供指导。

> [!NOTE]
> 其他说明格式及其支持情况因环境而异。依赖某种格式之前，请先查阅[自定义说明支持参考][custom-instructions-support]。

## 探索本项目中的自定义说明文件

入门项目已包含一组说明文件。在做出改动之前，先看看现有内容，以便了解其影响。

1. 返回 Codespace。
2. 在 Codespaces 编辑器（而不是终端）中，打开 `.github/copilot-instructions.md`。
3. 浏览该文件，留意其中对项目的简要描述和编码指导。这些说明适用于在此存储库中与 Copilot 的每次交互。
4. 打开 `.github/instructions` 文件夹并浏览其中的文件。注意其中有针对 Astro 文件、Drizzle 数据层、测试等的说明。
5. 打开 `.github/instructions/unit-tests.instructions.md`。注意顶部的 `applyTo` 字段——它设置了一个 glob，用于确定说明适用于哪些文件。
6. 打开 `.github/instructions/drizzle.instructions.md`，留意其中指向其他说明文件和现有项目文件的链接。这样可以将较大的说明集拆分为更小的可复用文件，并让 Copilot 参照示例。

## 更新说明文件以匹配团队指导

现有文件是个不错的开端，但仍有缺口。修改核心的 `copilot-instructions.md` 文件，确保新生成的 TypeScript 添加 TSDoc 注释。

1. 在 `.github/copilot-instructions.md` 中，找到标题为 **Code formatting guidance** 的部分，大约在第 35 行。
2. 将以下内容添加为该部分的最后一个要点：

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

文件会自动保存！

## 使用更新后的指导

Copilot CLI 在对话开始时加载存储库说明。保存更新后的说明后，先退出再恢复筛选对话，这样 Copilot 会以新的指导开始，同时不会丢失功能上下文。

1. 如果筛选对话仍处于打开状态，输入 `/exit` 将其关闭。Copilot CLI 会自动保存对话。
2. 在 `game-filters-cli` 分支的存储库根目录下，恢复已保存的对话：

   ```bash
   copilot --resume
   ```

   如果出现提示，选择筛选对话，并确认已检出 `game-filters-cli` 分支。
3. 让 Copilot 应用更新后的指导：

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. 输入 `/diff`，通读有改动的 TypeScript 文件。留意新生成的 TSDoc 注释，并确认它们准确说明了代码。

## 总结与后续步骤

已经了解 Copilot CLI 如何从说明文件获取上下文，并将新标准应用到功能上。具体来说：

- 了解了存储库说明和按路径限定范围的说明文件如何传达给智能体。
- 更新了说明文件，确保遵循编码标准。
- 观察了说明文件对代码的影响。

接下来，将[自定义并运行可复用的 quality-checks 技能][next-lesson]，确保一致地运行 lint 和测试。

## 资源

- [为 Copilot CLI 添加自定义说明][instruction-files]
- [自定义说明支持][custom-instructions-support]
- [创建自定义说明的最佳实践][instructions-best-practices]
- [Awesome Copilot——说明文件及其他资源的集合][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
