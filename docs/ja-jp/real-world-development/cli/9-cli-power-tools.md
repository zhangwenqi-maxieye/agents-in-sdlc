---
title: "レッスン 9 - GitHub Copilot CLI のスラッシュ コマンド"
description: "コンテキストの管理、モデルの選択、セッションの共有、任意のクラウドへの委任のためのスラッシュ コマンドを確認します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

優れた CLI ツールの多くと同様に、GitHub Copilot CLI には操作用のスラッシュ コマンドが数多く用意されています。これらのコマンドを使うと、高度な機能、内部の情報、追加の構成オプションを利用できます。`/diff`、`/mcp`、`/skills`、`/agent`、`/pr` などは、すでに使いました。ここでは、ほかの便利なコマンドをいくつか見てみましょう。

このレッスンでは、次の内容を学習します。

- `/context` と `/compact` を使って、Copilot が会話のコンテキストをどのように管理するかを確認する。
- `/model` を使って、利用できるモデルを確認する。
- `/share` でセッションをエクスポートまたは共有する方法を学ぶ。
- 並列作業、worktree、クラウド エージェントへの委任のための、任意のコマンドを確認する。

## シナリオ

CLI の中心となるワークフローは一通り終わりました。ここでは、追加の機能として、コンテキストの管理、モデルの切り替え、セッションの共有、そして必要に応じて [Copilot cloud agent][about-cloud-agent] への作業の委任を見ていきます。

## Copilot CLI のコンテキストを確認する

より大きく複雑なタスクに取り組んでいると、モデルのコンテキスト ウィンドウの上限に達することがあります。Copilot CLI は、必要に応じて会話を自動的に圧縮します。また、スラッシュ コマンドを使って、自分で確認や圧縮もできます。

1. Codespace に戻り、Copilot CLI が開いていない場合は、リポジトリ ルートから起動します。
2. 次のコマンドを入力します。

   ```plaintext
   /context
   ```

3. モデル、現在のトークン使用量、そしてコンテキストがシステム instruction、ツール、メッセージ、空き領域にどのように分けられているかに注目します。
4. 会話を圧縮します。

   ```plaintext
   /compact
   ```

5. もう一度 `/context` を入力し、結果を比較します。会話がすでに小さい場合は、大きな変化がないこともあります。

> [!NOTE]
> Copilot CLI は、ウィンドウが埋まるにつれて、コンテキストを自動的に圧縮します。タイミングを自分で選びたいときは、`/compact` を使います。無関係なタスクに切り替えて、新しい会話にしたいときは、`/clear` または `/new` を使います。

## モデルを選ぶ

モデルごとに得意な分野が異なり、開発者ごとに好みも異なります。Copilot CLI では、使いたいモデルを一覧表示して選択できます。

1. 次のコマンドを入力します。

   ```plaintext
   /model
   ```

2. 利用できるモデルと使用状況の情報を確認します。
3. 現在のモデルのままにするか、別のモデルを選択するか、<kbd>Esc</kbd> を押して一覧を閉じます。

## セッションを共有する

チームで協力し、学んだことを共有すると、全員が AI ツールをうまく使えるようになります。`/share` コマンドを使うと、セッションを Markdown または HTML ファイルにエクスポートしたり、共有可能なリンクを作成したり、GitHub gist として公開したりできます。

1. `/help` を入力し、インストールしているバージョンの `/share` のオプションを確認します。
2. このセッションを共有したい場合は、ローカルの Markdown にエクスポートする `/share file` など、目的に合った宛先を選択します。
3. 誰かに送信したり公開したりする前に、エクスポートした内容を確認します。セッションのエクスポートには、プロンプト、応答、プロジェクトの詳細が含まれる場合があります。

リンクや gist の公開は任意です。チームが共有を意図していないリポジトリや会話の内容は、公開しないでください。

## 任意: スケールアウトまたは委任する

ワークショップの中心となる部分は完了しました。Copilot CLI には、より大きなタスク向けのコマンドもあります。

- `/fleet` は、独立したサブタスクをサブエージェントに分割し、並列に実行できます。
- `/worktree` は、別のタスク用に、分離された Git worktree を作成できます。
- `/delegate` は、タスクを Copilot cloud agent に送信できます。cloud agent は非同期で動作し、pull request を開く場合があります。

これらのコマンドは、worktree やリモートでの作業が追加で作成される場合があるため、任意としています。試す前に、新しく、範囲が明確なタスクを開始し、結果は通常のワークフローでレビューしてください。非同期のエージェント作業をさらに掘り下げたい場合は、[cloud agent ワークショップ][cloud-workshop]に進みます。

## まとめと次のステップ

Copilot CLI のスラッシュ コマンドを使うと、構成の変更、セッションの共有、内部で起きていることの確認ができます。このレッスンでは、次のことを行いました。

- `/context` と `/compact` を使って、Copilot が会話のコンテキストをどのように管理するかを確認した。
- `/model` を使って、利用できるモデルを確認した。
- `/share` でセッションをエクスポートまたは共有する方法を学んだ。
- 並列作業、worktree、クラウド エージェントへの委任のための、任意のコマンドを確認した。

ほかにも、Copilot CLI で試せるスラッシュ コマンドがたくさんあります。最後に、[学んだことを振り返り][next-lesson]、学習を続けるための次のステップを確認しましょう。

## リソース

- [Copilot CLI コマンド リファレンス][cli-reference]
- [Copilot CLI のコンテキスト管理][context-management]
- [Copilot cloud agent について][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
