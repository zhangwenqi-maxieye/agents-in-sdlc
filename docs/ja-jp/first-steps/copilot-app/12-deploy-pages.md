---
title: "レッスン 12 - GitHub Pages でサイトをデプロイする"
description: "GitHub Copilot app を使って Pages ワークフローを構成し、その pull request をレビューして、公開された Space Quiz を確認します。"
authors:
  - jamesmontemagno
lastUpdated: 2026-10-12
---

GitHub Pages でデプロイして、Space Quiz を一般公開します。Copilot はワークフローの準備とデプロイの案内を行えますが、変更内容をレビューし、サイトが公開されたことを確認する責任は自分にあります。

このレッスンでは、次の内容を学習します。

- Copilot に GitHub Pages のデプロイ構成を依頼する。
- マージする前に、ワークフローと pull request をレビューする。
- デプロイを追跡し、公開されたサイトを確認する。

## シナリオ

Space Quiz はすでに GitHub リポジトリにありますが、誰でも気軽に試せる手段がまだありません。単一ファイルのサイトを GitHub Pages で公開すれば、サーバーやランタイムの依存関係を追加せずに、公開 URL から利用できるようになります。

## Copilot にデプロイの準備を依頼する

> [!WARNING]
> pull request を作成すると、コードが commit および push される場合があります。このプロンプトを送信する前に、承認設定と送信先のリポジトリを確認してください。**Approve all** を選んでいる場合、別途確認のプロンプトは表示されません。

`space-quiz` の Copilot app セッションで、次のプロンプトを送信します。

```plaintext
Prepare a GitHub Pages deployment for this repository. Create a GitHub Actions workflow that builds the website if needed and deploys it to GitHub Pages after changes reach the default branch. Add a README describing the app and how to run it locally if one does not already exist. Create a pull request with these changes and report its link and any required Pages settings or permissions. Do not merge, enable auto-merge, change Pages settings, or deploy. Stop and wait for my review.
```

## ワークフローと pull request をレビューする

1. リポジトリに README がまだない場合にのみ、README が追加されていることを確認します。
2. ワークフローのビルド手順とデプロイ手順、トリガー、権限を含め、pull request の変更内容をレビューします。
3. ワークフローが、マージ前の pull request ではなく、既定のブランチからデプロイされることを確認します。
4. 修正が必要な場合は依頼し、更新された差分を確認します。マージを許可する前に、必須の pull request チェックが通過するのを待ちます。

## マージとデプロイを許可する

> [!WARNING]
> 次のプロンプトは、レビュー済みの pull request のマージ、リポジトリの Pages 設定の変更、サイトの公開をエージェントに許可するものです。レビューを完了し、リポジトリと pull request を確認してから送信してください。承認設定によっては、これらの操作が追加の確認なしで実行される場合があります。

`<PR_NUMBER>` をレビューした pull request の番号に置き換えて、このプロンプトを別途送信します。

```plaintext
I have reviewed pull request <PR_NUMBER> in this repository and authorize its merge and deployment. Enable GitHub Pages using GitHub Actions, merge that pull request only after required checks pass, and monitor the deployment until it succeeds. Report the final URL of the live website. If you lack permission to enable Pages or merge, tell me exactly what I need to approve or do; do not report success until the site is live.
```

![3 段階の図。マージされた space-quiz の pull request、Build website、Upload artifact、Deploy to Pages の各ステップが成功した GitHub Actions の Deploy website 実行、yourname.github.io/space-quiz/ で公開された Space Quiz を示しています。](../../../_images/first-steps-app-pages-deploy.svg)

## デプロイを確認する

1. GitHub Actions のデプロイ実行を追跡し、成功するまで待ちます。
2. 報告された URL を開き、Space Quiz が読み込まれることを確認します。

エージェントが Pages を有効にできない場合や pull request をマージできない場合は、エージェントが示す具体的な手順に従ってください。デプロイが成功し、公開サイトが読み込まれるまでは、タスクが完了したとみなさないでください。

## まとめと次のステップ

Space Quiz が公開サイトとして利用できるようになりました。エージェントの報告に頼らず、自分でデプロイを確認できました。[レッスン 13: レビューと次のステップ][next-lesson]に進みます。

[next-lesson]: ../13-review/
