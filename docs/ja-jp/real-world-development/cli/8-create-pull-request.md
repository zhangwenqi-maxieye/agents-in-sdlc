---
title: "レッスン 8 - 機能の PR を作成してマージする"
description: "フィルタリング、instruction、スキルの更新、QA プロファイル、テストをまとめてレビューし、PR を作成して Agent Merge を使います。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

フィルタリングの実装、instruction の更新、スキルの更新、品質保証 (QA) プロファイル、テストは、1 つのブランチに保存されています。これらをまとめてレビューし、pull request を開きます。星評価の pull request (PR) は自分でマージしましたが、今回は **Agent Merge** にプロセスの管理を任せます。

> [!NOTE]
> 通常は、機能、instruction の更新、スキルの更新、QA エージェントを、いくつかの PR に分けます。ワークショップを効率よく進めるために、フィルタリングと品質ワークフローの全体を 1 つの会話とブランチにまとめており、その作業のすべてがこの PR に含まれます。

このレッスンでは、次の内容を学習します。

- Agent Merge とは何か、マージのライフサイクルをどのように自動化するかを学ぶ。
- 機能の変更全体と、検証の証拠を確認する。
- フィルタリングの PR を作成する。
- レビュー後にのみ Agent Merge を有効にし、PR がマージされたことを確認する。

## シナリオ

フィルタリングのワークフローを通じて、Copilot を使って機能を計画、実装、検証してきました。Tailspin Toys では、残りの PR 作業を自動化しつつ、マージの承認は開発者の管理下に置きたいと考えています。

## Agent Merge の紹介

**Agent Merge** は、pull request を取り込むために残っている作業を自動化します。有効にすると、Copilot は PR を妨げているものに取り組みます。失敗している継続的インテグレーション (CI) チェックの修正、レビュー コメントへの対応、必要に応じたリベースを行い、リポジトリで許可されている場合は GitHub の自動マージを有効にします。

ここまでは、**Merge pull request** を自分で選択してきました。Agent Merge は、その役割を引き受けられます。作業をレビューし、準備ができたと判断してから、Agent Merge を有効にしてください。

## Agent Merge で PR を管理する

すべてのコードが作成できたので、まとめてレビューし、PR を作成して、残りのプロセスを Agent Merge に管理させます。

1. Codespace に戻ります。
2. `/agent` を入力して、エージェントのダイアログを開きます。
3. 選択肢の一覧から **Default** を選び、<kbd>Enter</kbd> を押します。
4. `/pr create` コマンドで、新しい PR を作成します。
5. `/pr agentmerge` で、Agent Merge を有効にします。
6. Copilot は、PR の継続的インテグレーションのプロセスを監視します。すべて成功すると、マージを実行します。
7. 「PR #14 was squash-merged successfully.」のようなメッセージが Copilot から表示されることを確認します。

> [!IMPORTANT]
> Agent Merge は、必須の承認、ブランチ保護、マージ キュー、リポジトリの設定、権限の不足を回避しません。ブロックされた場合は、報告された理由を読み、リポジトリで許可されていれば、レビュー済みのマージを手動で完了してください。

## まとめと次のステップ

コードの生成、コードのテストと検証、そして pull request のプロセスなど、開発プロセスのいくつかの部分を自動化しました。このレッスンでは、次のことを行いました。

- Agent Merge とは何か、マージのライフサイクルをどのように自動化するかを学んだ。
- 機能の変更全体と、検証の証拠を確認した。
- フィルタリングの PR を作成した。
- レビュー後にのみ Agent Merge を有効にし、PR がマージされたことを確認した。

次は、コンテキスト、モデル、共有、任意のクラウドへの委任に関する、[Copilot CLI の便利なスラッシュ コマンドを確認します][next-lesson]。

## リソース

- [Copilot CLI で pull request を管理する][manage-prs]
- [Copilot CLI コマンド リファレンス][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
