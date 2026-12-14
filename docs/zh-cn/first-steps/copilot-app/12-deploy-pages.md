---
title: "第 12 课 - 使用 GitHub Pages 部署站点"
description: "使用 GitHub Copilot 应用配置 Pages 工作流，审查其拉取请求，并验证已上线的 Space Quiz。"
authors:
  - jamesmontemagno
lastUpdated: 2026-10-12
---

使用 GitHub Pages 部署 Space Quiz，为它提供一个公开的家。Copilot 可以准备工作流并引导部署，但仍需自行负责审查改动并确认站点已经上线。

本课将：

- 让 Copilot 配置 GitHub Pages 部署。
- 在合并之前审查工作流和拉取请求。
- 跟踪部署过程并验证已发布的站点。

## 场景

Space Quiz 已经在 GitHub 存储库中，但人们仍需要一种简单的方式来试用。使用 GitHub Pages 发布这个单文件站点，即可通过公开 URL 访问，无需添加服务器或运行时依赖项。

## 让 Copilot 准备部署

> [!WARNING]
> 创建拉取请求可能会提交并推送代码。发送此提示之前，请检查批准设置和目标存储库。如果选择 **Approve all**，不要期待出现单独的确认提示。

在 `space-quiz` 的 Copilot 应用会话中，发送以下提示：

```plaintext
Prepare a GitHub Pages deployment for this repository. Create a GitHub Actions workflow that builds the website if needed and deploys it to GitHub Pages after changes reach the default branch. Add a README describing the app and how to run it locally if one does not already exist. Create a pull request with these changes and report its link and any required Pages settings or permissions. Do not merge, enable auto-merge, change Pages settings, or deploy. Stop and wait for my review.
```

## 审查工作流和拉取请求

1. 确认仅在存储库尚无 README 时才添加 README。
2. 审查拉取请求中的改动，包括工作流的构建和部署步骤、触发器和权限。
3. 确认工作流从默认分支部署，而不是从未合并的拉取请求部署。
4. 请求进行必要的更正，并审查更新后的差异。等待必需的拉取请求检查通过后，再授权合并。

## 授权合并和部署

> [!WARNING]
> 以下提示授权智能体合并已审查的拉取请求、更改存储库的 Pages 设置并发布站点。仅在完成审查并确认存储库和拉取请求后再发送。批准设置可能允许这些操作在没有再次确认的情况下执行。

将 `<PR_NUMBER>` 替换为已审查的拉取请求的编号，然后发送这个单独的提示：

```plaintext
I have reviewed pull request <PR_NUMBER> in this repository and authorize its merge and deployment. Enable GitHub Pages using GitHub Actions, merge that pull request only after required checks pass, and monitor the deployment until it succeeds. Report the final URL of the live website. If you lack permission to enable Pages or merge, tell me exactly what I need to approve or do; do not report success until the site is live.
```

![三阶段示意图：已合并的 space-quiz 拉取请求；成功的 GitHub Actions Deploy website 运行，包含 Build website、Upload artifact 和 Deploy to Pages 步骤；以及位于 yourname.github.io/space-quiz/ 的在线 Space Quiz。](../../../_images/first-steps-app-pages-deploy.svg)

## 验证部署

1. 跟踪 GitHub Actions 部署运行，直至成功。
2. 打开报告的 URL，确认 Space Quiz 已加载。

如果智能体无法启用 Pages 或合并拉取请求，请按它给出的具体指示操作。在部署成功且在线站点加载之前，不要将任务视为完成。

## 总结与后续步骤

Space Quiz 现在已成为在线站点，并且是经过自己验证部署，而不是依赖智能体的报告。继续学习[第 13 课：回顾与后续步骤][next-lesson]。

[next-lesson]: ../13-review/
