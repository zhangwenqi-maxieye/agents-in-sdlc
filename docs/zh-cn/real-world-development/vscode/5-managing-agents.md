---
title: "练习 5 - 监控和管理代理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义代理][previous-lesson] |
|:--|

让 GitHub Copilot 进入代理模式后，它会自主工作：探索代码库、提出更改、编辑文件并运行命令。由于这些工作是在本机上实时进行的，VS Code 中的 Copilot Chat 会实时显示每次工具调用和每处文件编辑。可以内联查看每个差异，接受或拒绝单项更改，并通过后续提示引导对话，在不离开编辑器的情况下完善或扩展工作。

在本练习中，将完成以下内容：

- 实时监控无障碍代理的工作。
- 查看并接受建议的文件编辑。
- 在会话进行中引导代理，在高对比度之外再添加浅色模式开关。

## 场景

[练习 4][previous-lesson] 中使用的无障碍自定义代理正在实现高对比度模式。工作进行期间，设计团队提出了额外的请求：他们还希望为觉得默认主题过暗的用户提供浅色模式开关。无需从头开始新对话，而是引导现有会话来扩展工作。

## 监控 Copilot 的进度

Copilot Chat 视图会显示代理采取的每一步，包括探索的文件、运行的命令和建议的编辑。每处文件编辑都会内联显示在聊天中，并附带差异以及 **Keep** / **Undo** 控件。

1. 返回练习 4 中的 Copilot Chat 视图。
2. 代理工作时，滚动聊天记录，观察每次工具调用。会看到文件读取、文件编辑以及它请求运行的所有终端命令。
3. 代理建议文件编辑时，差异会内联显示：
    - 选择 **Keep** 接受更改。
    - 选择 **Undo** 撤销更改，让代理重新处理。
4. 也可以打开聊天顶部的 **Files changed** 指示器，查看代理在本次会话中修改的完整工作集。

> [!NOTE]
> 如果某次工具调用请求权限（例如运行终端命令），代理会暂停并显示 **Allow** 提示。只批准确认可以接受的命令。

5. 等待代理完成高对比度模式的实现。应会看到一条总结其所做更改的最终消息。

## 引导代理添加浅色模式

高对比度模式已就绪，现在在同一对话中扩展，添加浅色模式开关。由于是在同一聊天会话中继续，代理会保留之前工作的全部上下文，包括它修改过的组件、使用的样式方法以及建立的本地存储模式。

1. 在 Copilot Chat 输入框中发送以下后续提示：

    ```plaintext
    Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
    ```

2. 代理会从上次中断的地方继续，查看已做的更改，并为浅色模式提出补充。
3. 与处理高对比度时一样，逐个审阅新增的编辑。对每个差异使用 **Keep** 或 **Undo**。
4. 如果代理走向了不希望的方向（例如，尝试以不喜欢的方式重构开关 UI），可以使用聊天输入框旁边的 **Stop** 按钮停止，然后发送说明性的后续消息。

> [!TIP]
> 引导进行中的会话比重新开始更快。可以使用后续提示要求调整（“simplify the CSS — use CSS variables instead of duplicating selectors”）、纠正方向（“don't add a third toggle, integrate light mode into the existing settings panel”）或扩大范围（“also add keyboard shortcuts for both toggles”）。

## 查看工作集

提交工作成果之前，快速检查代理涉及的所有内容。

1. 在 VS Code 中打开 **Source Control** 视图。
2. 查看完整的已更改文件列表。应能看到对 Astro 组件、样式和相关测试的更新。
3. 打开几个已更改的文件，逐个查看差异。确认自定义代理中的无障碍模式已体现，包括 ARIA 属性、键盘导航、语义化 HTML 以及通过本地存储实现的持久化。
4. 满意后，在 Source Control 面板中暂存并提交更改。将在[下一课][next-lesson]中发布这些更改。

## 总结和后续步骤

已使用 Copilot Chat 代理模式监控并引导一个进行中的会话：在每处文件编辑落地时进行审阅，接受或拒绝更改，并通过后续提示扩展工作，同时不丢失上下文。

在本课中，已了解：

- 实时监控代理的工作。
- 接受和拒绝单项文件编辑。
- 通过后续提示在会话进行中引导方向。

在[下一课][next-lesson]中，将把无障碍工作发布为拉取请求，并审阅本地自定义代理在整个实验中产生的更改。

## 资源

- [VS Code 中的 Copilot Chat][copilot-chat-vscode]
- [使用代理模式][agent-mode]

---

| [← 上一课：自定义代理][previous-lesson] | [下一课：迭代 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
