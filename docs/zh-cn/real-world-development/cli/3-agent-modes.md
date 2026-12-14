---
title: "第 3 课 - 智能体模式：计划与 Autopilot"
description: "使用计划模式确定方案，使用 Autopilot 根据议题构建筛选功能，并使用交互模式审查结果。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

前面先为项目添加了一项小功能，但更大的改动需要更稳健的流程。好在 GitHub Copilot CLI 可以融入组织现有的工作流，确保以正确的方式构建正确的内容。这是几节课中的第一节，将遵循典型的智能体驱动开发流程：从议题生成新功能，确保代码有效、功能符合预期，并最终顺利合并到项目中。

> [!NOTE]
> 在后续的功能工作流中，将继续使用同一个对话和同一个分支。通常，不同类型的文件会使用不同的分支或 PR，但这里走个捷径，以便专注于核心概念。

首先，本课将：

- 从 GitHub 议题启动新的 Copilot 对话。
- 在计划模式下定义需求。
- 使用 Autopilot 模式实现新功能。
- 审查代码。
- 在转发的浏览器中手动验证功能。

继续推进该功能时，还将更新存储库说明、自定义现有的 `quality-checks` 技能、添加 MCP 验证、创建 QA 智能体，并创建功能 PR。

## 场景

Tailspin Toys 的目录不断扩充，访客需要按类别和发行商缩小游戏范围。待办议题描述了该功能，但诸如如何组合多个类别等细节，需要先达成一致再编码。先使用计划模式确定这些决策，再通过 Autopilot 授权一次有边界的实现。

## 背景

将 AI 编码智能体引入开发流程，并不会改变基本原则，反而让这些原则更加重要。大多数开发者的流程类似于：

1. 从描述待办工作的已提交议题开始。
2. 制定需要构建内容的计划。
3. 构建并审查代码。
4. 运行测试以验证代码。
5. 手动验证新功能。
6. 创建拉取请求 (PR)。
7. 代码审查通过且持续集成流程成功后，合并代码。

> [!NOTE]
> 具体细节因团队和组织而异，但大多是上述流程的变体。

坚持这种标准做法，可以确保 AI 生成的代码满足既定要求，并与手写代码经过同样的审核流程。

## 对话模式

**对话模式**决定智能体拥有多大的自主权。按 <kbd>Shift</kbd>+<kbd>Tab</kbd> 在各模式之间循环切换：

- **交互模式 (Interactive)**：人与智能体协同工作。智能体提出改动建议，并等待输入后再继续。
- **计划模式 (Plan)**：智能体先制定计划，且不能编辑项目文件。
- **Autopilot**：智能体自主工作——编写代码、运行测试并迭代，直至任务完成。

先从计划模式开始，审阅计划，再使用 Autopilot 实施。

## 从议题开始

开始筛选工作前，先返回 Codespace，确认存储库和终端已就绪。

1. 返回 Codespace。如果已停止，先重新启动再继续。
2. 确认星级评分 PR 已合并。
3. 如果终端尚未打开，按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）。
4. 更新 `main`，然后为筛选工作创建分支：

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. 启动 Copilot CLI：

   ```bash
   copilot --yolo
   ```

6. 按两次 <kbd>Tab</kbd> 打开 **Issues** 选项卡。
7. 按 <kbd>A</kbd> 显示所有议题。
8. 使用方向键高亮标题为 **Allow users to filter games by category and publisher** 的议题。
9. 按 <kbd>C</kbd> 将该议题添加到提示中，并返回 **Session** 选项卡。

注意，提示现在以 `#7`（或类似编号）开头。使用 `#` 可以将 GitHub 上的议题或拉取请求 (PR) 引入上下文。

## 规划筛选功能

规划让人有机会在交给 Copilot 之前，先确定实现功能或执行任务的方法。对于任何复杂的工作，花一点时间规划总是值得的。切换到计划模式，让 Copilot 制定计划。

1. 按 <kbd>Shift</kbd>+<kbd>Tab</kbd> 切换到计划模式。确认提示下方的模式指示器显示 **Plan**。
2. 在上一步添加的议题引用之后，输入以下提示：

   ```plaintext
   Create a plan for implementing this feature.
   ```

Copilot 开始制定计划！它会先探索项目，然后确定最佳方案。

3. 过程中，Copilot 可能会就筛选功能应如何工作提出问题。根据个人偏好回答即可，这里没有错误答案。
4. 计划完成后，按 <kbd>Control</kbd>+<kbd>E</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>E</kbd>（Windows/Linux）展开计划。
5. 上下滚动审阅计划。
6. 让 Copilot 修改计划中与所做决策不符的部分。

## 批准 Autopilot

计划已编写并审阅，可以开始实施了。使用 Autopilot 让 Copilot 自行推进。

Autopilot 允许 Copilot 针对问题不断迭代，直到它认为任务已完成。

1. 选择 **Accept plan and build on autopilot (recommended)**，或已安装版本中类似标签的选项。
2. 确认提示下方的模式指示器显示 **Autopilot**。
3. 观察 Copilot 按既定计划迭代、生成代码并运行测试。

> [!NOTE]
> 批准后可能立即开始实施，因此请先审阅计划。如果 Copilot 报告缺少依赖项或端口冲突，应先解决环境问题，再将检查视为完成。

## 审查并验证实现

代码生成后，与任何其他代码一样，需要先审查再合并。既要审查代码，也要运行站点，确保一切正常。

1. 按 <kbd>Shift</kbd>+<kbd>Tab</kbd> 进入交互模式。确认模式指示器不再显示 **Plan** 或 **Autopilot**。
2. 输入 `/diff`，检查筛选功能的实现和测试。
3. 将结果与议题以及规划期间做出的决策进行对比。
4. 代码审查完毕后，按 <kbd>Esc</kbd> 退出差异视图。
5. 查看项目检查的输出，并让 Copilot 解决所有失败项。

## 探索新功能

代码看起来没问题，但能运行吗？像之前一样启动应用，并通过 Codespaces 转发的端口打开站点。

1. 让 Copilot 启动应用：

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. 当 Codespaces 提示端口 `4321` 可用时，选择 **Open in Browser**。
3. 试用类别筛选、发行商筛选，以及计划中约定的各种组合。
4. 确认重置和空结果的行为符合议题和所做的决策。
5. 返回 Codespace，让 Copilot 停止它启动的开发服务器。

## 总结与后续步骤

已经使用不同的对话模式构建并审查了一项功能。本课中：

- 从 GitHub 议题启动了新的 Copilot 对话。
- 在计划模式下定义了需求。
- 使用 Autopilot 模式实现了新功能。
- 审查了代码。
- 在转发的浏览器中手动验证了功能。

接下来，通过[使用自定义说明][next-lesson]深入了解代码是如何生成的，并确保其遵循已记录的实践。

## 资源

- [GitHub Copilot CLI 中的 Autopilot][autopilot]
- [Copilot CLI 命令参考][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
