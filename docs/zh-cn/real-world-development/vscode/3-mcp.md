---
title: "练习 3 - 使用 Playwright MCP 服务器测试功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：代理模式][previous-lesson] · [下一课：自定义代理 →][next-lesson]

刚刚已使用代理模式构建了筛选功能。在创建拉取请求之前，应确认它在浏览器中确实可用。与其亲自逐项点击测试，不如连接 **Playwright MCP 服务器**，让 Copilot 驱动真实的浏览器来测试该功能，然后发布分支并创建 PR。

在本练习中，将完成以下内容：

- 了解什么是 Model Context Protocol (MCP)，以及 MCP 服务器如何为 Copilot 扩展新工具，
- 将 Playwright MCP 服务器添加到工作区，
- 让 Copilot 使用它在浏览器中手动测试筛选功能，
- 发布分支并为筛选工作创建拉取请求。

## 什么是 Model Context Protocol (MCP)？

当代理模式能够触及编辑器之外的范围时，其功能会强大得多。Copilot 通过 Model Context Protocol (MCP) 实现这一点，它是代理与外部工具和服务通信的标准方式。

![展示代理模式内部工作原理的示意图，以及它如何与上下文、LLM 和工具交互，其中的工具包括由 MCP 服务器和 VS Code 扩展提供的工具](../../../_images/ex1-mcp-diagram.png)

[Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) 为 AI 代理提供了与外部工具和服务通信的方式。借助 MCP，AI 代理可以与外部工具和服务实时通信，从而访问最新信息（使用资源）并代为执行操作（使用工具）。

这些工具和资源通过 MCP 服务器访问，MCP 服务器充当 AI 代理与外部工具和服务之间的桥梁，负责管理 AI 代理与外部工具（如现有 API 或 NPM 包等本地工具）之间的通信。每个 MCP 服务器代表 AI 代理可以访问的一组不同的工具和资源。

几个常用的现有 MCP 服务器包括：

- **[GitHub MCP 服务器](https://github.com/github/github-mcp-server)**：提供一组用于管理 GitHub 存储库的 API，使 AI 代理能够执行创建新存储库、更新现有存储库以及管理 issue 和拉取请求等操作。
- **[Playwright MCP 服务器](https://github.com/microsoft/playwright-mcp)**：使用 Playwright 提供浏览器自动化功能，使 AI 代理能够执行导航到网页、填写表单和点击按钮等操作。

还有许多其他 MCP 服务器提供对不同工具和资源的访问。GitHub 托管了一个 [MCP 注册表](https://github.com/mcp)，以提升生态系统的可发现性并促进贡献。

> [!CAUTION]
> 在安全方面，应像对待项目中的其他依赖项一样对待 MCP 服务器。使用 MCP 服务器之前，请仔细审查其源代码、核实发布者，并考虑其安全影响。只使用信任的 MCP 服务器，并谨慎授予对敏感资源或操作的访问权限。

## 查看 MCP 配置

`.vscode/mcp.json` 文件用于配置此 VS Code 工作区中可用的 MCP 服务器。

1. 在 codespace 中打开 `.vscode/mcp.json`。
2. 应会看到已为你配置好 `github` 服务器：

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        }
      }
    }
    ```

此 `github` 条目随项目模板提供，这也是 Copilot 在上一练习中能够读取积压 issue 的原因。它使用[远程 GitHub MCP 服务器][remote-github-mcp-server]，因此无需在本地安装任何内容：VS Code 通过 HTTP 连接到它，首次使用其工具时需要使用 GitHub 进行身份验证。

## 添加 Playwright MCP 服务器

现在添加第二个服务器。[Playwright MCP 服务器][playwright-mcp-server]为 Copilot 提供了一个可控制的浏览器，这正是测试功能所需要的。

1. 在 `.vscode/mcp.json` 中，在 `github` 旁边添加一个 `playwright` 条目，使文件如下所示：

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        },
        "playwright": {
          "command": "npx",
          "args": ["@playwright/mcp@latest", "--headless"]
        }
      }
    }
    ```

2. 保存文件。

与远程 `github` 服务器不同，`playwright` 是**本地**服务器：VS Code 通过运行 `npx @playwright/mcp@latest` 在本机启动它。`--headless` 标志告诉 Playwright 在不显示窗口的情况下运行浏览器，这在没有桌面可供显示的 codespace 中是必需的。

> [!NOTE]
> Tailspin Toys 项目已使用 Playwright 进行端到端测试，因此 Playwright 所需的浏览器通常已安装。如果 Copilot 之后报告缺少浏览器，请让它运行 `npx playwright install chromium` 后重试。

## 启动并信任服务器

VS Code 会**按需**启动 MCP 服务器：Copilot 首次需要某个服务器的工具时，VS Code 会启动它，并要求确认是否信任它。

1. 在 `.vscode/mcp.json` 中，`playwright` 条目上方会出现 **Start** 操作。选择它可立即启动服务器，并确认配置正确。
2. 如果 VS Code 要求确认是否信任该服务器，请查看配置，并选择信任，以便服务器可以启动。

手动启动是可选的。如果跳过，VS Code 会在下一步 Copilot 首次需要其工具时启动服务器（并提示信任它）。

## 测试筛选功能

[Playwright MCP 服务器][playwright-mcp-server]为 Copilot 提供了一个可以驱动的真实浏览器。无需亲自点击应用来检查工作成果，代理可以打开页面、导航、应用筛选器并将结果反馈回来，然后总结所见内容。这是无需离开对话就能确认功能是否符合预期的最快方式。

在底层，Playwright MCP 服务器基于页面的[无障碍树][playwright-mcp-server]而不是屏幕截图工作。这意味着代理像辅助技术一样，针对结构化、带标签的元素（按钮、链接、列表项）进行推理，因此一次快速的功能检查同时也是一次轻量的无障碍健全性检查。

服务器连接且应用运行后，让 Copilot 测试刚构建的筛选功能：

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot 会通过 Playwright MCP 服务器启动浏览器，逐步执行每个步骤，并报告发现的结果。对照 issue 中的验收标准阅读其摘要。如果发现异常，请提出后续问题，或在创建拉取请求之前让它返回修复代码。

> [!NOTE]
> 进行此测试时，应用需要运行在 `http://localhost:4321`。如果已停止开发服务器，请在发送提示之前重新启动。Copilot 首次使用 Playwright MCP 服务器时，可能需要下载浏览器。如果它报告缺少浏览器，请让它运行 `npx playwright install chromium` 后重试。

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## 发布分支并创建拉取请求

确认功能正常后，就可以创建拉取请求 (PR)，供团队审阅。第一步是发布 `filtering-vscode` 分支。

1. 在 codespace 中打开 **Source Control** 面板，查看 Copilot 所做的更改。
2. 选择 **+** 图标暂存更改。
3. 使用 **Sparkle** 按钮生成提交消息。

   ![显示所做更改的 Source Control 面板屏幕截图](../../../_images/ex3-source-control-changes.png)

4. 选择 **Publish**，将分支推送到存储库。

## 创建拉取请求

创建拉取请求有多种方式，包括通过 github.com 和 GitHub 命令行界面 (CLI)。不过既然已在使用 GitHub Copilot，不妨让它来创建 PR。它可以找到相关 issue，并创建与之关联的 PR。

1. 打开 Copilot Chat 面板，选择 **New Chat** 开始新会话。
2. 确保在代理下拉列表中选择了 **Agent**，使 Copilot 可以使用 GitHub 工具。
3. 让 Copilot 创建 PR：

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. 根据需要，选择 **Continue**，允许 Copilot 执行收集信息和执行操作所需的任务。首次使用 GitHub 工具时，可能会提示使用 GitHub 进行身份验证，按提示允许即可。
5. 留意 Copilot 如何搜索 issue、找到正确的 issue 并创建 PR。
6. 选择 Copilot 生成的链接查看拉取请求，但**暂时不要合并**。

## 总结和后续步骤

恭喜！在本练习中，已完成以下内容：

- 了解了什么是 Model Context Protocol (MCP)，以及 MCP 服务器如何为 Copilot 扩展新工具，
- 将 Playwright MCP 服务器添加到工作区，
- 在发布之前，使用它在浏览器中手动测试筛选功能，
- 发布分支并为筛选工作创建拉取请求。

刚刚使用 MCP 服务器*测试*了一项功能，但 MCP 只是扩展 Copilot 的方式之一。接下来，[创建自定义代理][next-lesson]，简化无障碍审查等专注型任务。

## 资源

- [MCP 到底是什么，为什么人人都在谈论它？][mcp-blog-post]
- [Microsoft Playwright MCP 服务器][playwright-mcp-server]
- [GitHub MCP 服务器][github-mcp-server]
- [GitHub MCP 注册表][mcp-registry]
- [VS Code 中的 MCP 服务器][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
