---
title: "第 6 课 - 使用 Playwright MCP 验证功能"
description: "在 Copilot CLI 中检查或配置 Playwright MCP，并用它在浏览器中探索筛选功能。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

如前所述，编写代码不只是写代码。还需要处理数据、外部服务，甚至让 Copilot 能使用更多自动化功能。这正是 MCP 服务器的用武之地。MCP 服务器让 Copilot 能够超越 CLI 的内置能力，获得更多工具和服务。

本课将：

- 了解模型上下文协议 (Model Context Protocol, MCP) 是什么，以及 Copilot CLI 如何使用它。
- 在 Playwright MCP 服务器尚不可用时添加该服务器。
- 让智能体驱动浏览器，探索筛选功能。

## 场景

单元测试和端到端测试固然重要，但验证 UI 的更新需要真正与 UI 交互。可以让 Copilot 像用户一样使用正在开发的网站，进一步将变更过程自动化，从而更有把握确认更新符合预期。

## 什么是模型上下文协议 (MCP)？

[模型上下文协议 (MCP)][mcp-blog-post] 为 AI 智能体提供了与外部工具和服务通信的方式。借助 MCP，AI 智能体可以实时与外部工具和服务通信，从而获取最新信息并代为执行操作。

这些工具和资源通过 MCP 服务器访问，它充当 AI 智能体与外部工具和服务之间的桥梁。每个 MCP 服务器代表 AI 智能体可以访问的一组不同的工具和资源。

几个常用的现有 MCP 服务器包括：

- **[GitHub MCP 服务器][github-mcp]**：提供用于管理 GitHub 存储库、议题和拉取请求的 API 访问。
- **[Playwright MCP 服务器][playwright-mcp-server]**：使用 Playwright 提供浏览器自动化能力。

还有许多其他 MCP 服务器。GitHub 托管了一个 [MCP 注册表][mcp-registry]，以提升生态系统的可发现性并促进贡献。

> [!CAUTION]
> 对待 MCP 服务器应像对待项目中的任何其他依赖项一样。使用前，请审查其源代码，核实发布者，并考虑其安全影响。

## 添加 Playwright MCP 服务器

如果 Playwright MCP 服务器尚不可用，请添加它，以便 Copilot 像用户一样与网站交互。

> [!NOTE]
> 如果 Copilot CLI 中已配置 Playwright MCP，请跳过这些设置步骤，继续下一节。

1. 返回 Codespace。
2. 在 Copilot CLI 中输入以下命令，打开添加 MCP 服务器的对话框：

   ```plaintext
   /mcp add
   ```

3. 在名称中输入 `playwright`，然后按 <kbd>Tab</kbd>。
4. 按 <kbd>Enter</kbd> 确认服务器类型为 **STDIO**，然后按 <kbd>Tab</kbd>。
5. 将以下内容粘贴到 **Command** 对话框中：

   ```plaintext
   npx -y @playwright/mcp@latest --headless --no-sandbox
   ```

6. 按 <kbd>Control</kbd>+<kbd>S</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>S</kbd>（Windows/Linux）保存新的 MCP 服务器。
7. 按 <kbd>Esc</kbd> 退出 MCP 对话框。

## 让 Copilot 通过 Playwright 探索功能

之前是手动确认功能符合预期。现在使用 Copilot 中可用的 Playwright MCP 服务器来完成同样的工作！

1. 使用以下提示，让 Copilot 使用 Playwright MCP 服务器验证功能：

   ```plaintext
   Start the app and use Playwright MCP to check filtering against the issue and our plan. Tell me what works and what doesn't, without making changes. Stop the server you started when you're done.
   ```

> [!NOTE]
> 其实不必告诉 Copilot 使用 MCP 服务器，它通常会自行判断。但既然已知应使用哪个服务器，不妨主动指明方向。这有助于获得更一致的结果，还能节省一些令牌。

2. 观察 Copilot 列出它在浏览器中为确认功能正常而执行的各个步骤。
3. 阅读报告，确认一切行为符合预期。

Copilot 会启动服务器，使用 Playwright 与网站交互，停止服务器，并给出报告。

## 总结与后续步骤

恭喜，已经在 Copilot CLI 中使用 Playwright MCP 服务器，在真实浏览器里探索了功能！回顾一下：

- 了解了模型上下文协议 (MCP) 是什么，以及 Copilot CLI 如何使用它。
- 在 Playwright MCP 服务器尚不可用时添加了该服务器。
- 让智能体驱动浏览器，探索了筛选功能。

接下来，将[创建一个 QA 自定义智能体][next-lesson]，让技能和浏览器工具在专家角色中协同工作。

## 资源

- [MCP 到底是什么？为什么大家都在谈论它？][mcp-blog-post]
- [Microsoft Playwright MCP 服务器][playwright-mcp-server]
- [向 Copilot CLI 添加 MCP 服务器][add-mcp]

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[add-mcp]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers
