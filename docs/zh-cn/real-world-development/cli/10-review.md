---
title: "第 10 课 - 总结与后续步骤"
description: "回顾 Copilot CLI 工作流、两个拉取请求、可复用的自定义功能以及更多资源。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

已经在一个连贯的 Tailspin Toys 工作流中使用了 GitHub Copilot CLI。具体来说：

- 准备了 Codespace，安装了 Copilot CLI，探索了项目，并找到了预置的筛选议题。
- 添加了星级评分，在转发的浏览器中审查了结果，并手动合并了第一个拉取请求 (PR)。
- 从筛选议题入手，在计划模式下确定方案，在 Autopilot 模式下构建，并在交互模式下审查。
- 使用自定义说明引导智能体，然后自定义了现有的 `quality-checks` 技能，并用它运行单元测试、lint 和类型检查。
- 添加了 Playwright 模型上下文协议 (MCP) 服务器，并用它在真实浏览器中探索筛选功能。
- 创建并选择了质量保证 (QA) 自定义智能体，以评估需求、覆盖率、技能结果和浏览器证据。
- 审查了完整的筛选改动，并为筛选 PR 授权了 Agent Merge。
- 探索了用于上下文、模型、共享和可选云端委派的斜杠命令。

## 交付成果

工作坊有两个 PR 里程碑，各自位于从最新 `main` 创建的独立分支上：

1. **星级评分：**在游戏卡片上显示现有的 `starRating` 以及明确的未评分状态。
2. **筛选与质量工作流：**实现筛选，更新说明并将其应用到功能上，自定义 `quality-checks` 报告，创建 QA 配置文件，并包含相关测试。

从规划筛选功能到创建其 PR，全程使用同一个对话和分支。为简化工作坊，这些工作合并在一个 PR 中。

## 不同类型的验证

代码通过多种方式得到检查：自动化测试、自己在浏览器中的检查，以及 Copilot 通过 MCP 进行的浏览器探索。`quality-checks` 技能运行了单元测试、lint 和类型检查，并以新的格式报告。QA 在创建 PR 之前，将这些结果与需求和测试覆盖率的审查结合起来。

新增的测试应填补真正的缺口；不需要新增测试的 QA 运行也可能是正确的。授权合并之前，应审查代码和证据，并在改动后刷新受影响的证据。

## 最佳实践

提供给 Copilot 的上下文和工具决定了它的工作成果。本工作坊中，更新了说明，自定义了技能，创建了 QA 配置文件，并配置了 MCP 服务器。这些自定义功能可在多次对话中复用，并可随团队需求的变化而调整。说明设定标准，技能描述可重复的任务，自定义智能体定义专家角色，MCP 服务器连接外部工具。应审查实际的改动和工具结果，而不只是智能体的摘要。

让**模式和模型**与任务相匹配。在构建之前使用**计划模式**梳理方案，使用**交互模式**在专注的改动中保持参与，使用 **Autopilot** 处理范围明确的任务。日常编辑选择速度更快的模型，复杂工作选择能力更强的模型。

上下文与基础设施同样重要。清楚地描述想要构建*什么*、*为什么*以及*如何*构建，会显著改变输出。

## 更多探索

核心工作流已经涵盖。还有几项值得一看的 CLI 功能：

- `/review`：让代码审查智能体分析改动。
- `/rubber-duck`：梳理问题并获得另一种视角。
- `/fleet`：并行编排相互独立的子任务。
- `/worktree`：隔离单独的任务。
- `/delegate`：将任务发送给 Copilot cloud agent。

## 后续步骤

提升任何工具使用水平的最好方法，就是持续使用。把它用于生产代码、业余项目，或者那个构思多年却一直没有动手构建的小应用。与团队分享心得，也向他们学习。当然，也别忘了查阅文档。

如果想在终端中扩展 Tailspin Toys，请继续学习可选的 [Foundry Backer Concierge 系列][foundry]。如需对比其他环境，可以探索 [VS Code 工作坊][vscode]、[GitHub Copilot 应用工作坊][app]或 [Copilot cloud agent 工作坊][cloud]。

## 资源

- [关于 GitHub Copilot CLI][about-cli]
- [Copilot CLI 命令参考][cli-reference]
- [自定义 Copilot CLI][customize-cli]
- [使用 Copilot CLI 管理拉取请求][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
