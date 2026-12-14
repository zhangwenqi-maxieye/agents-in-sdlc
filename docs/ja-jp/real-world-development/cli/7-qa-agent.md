---
title: "レッスン 7 - QA エージェントを作成して使う"
description: "Issue の要件、quality-checks スキル、Playwright MCP を組み合わせた QA カスタム エージェントを作成します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

`quality-checks` スキルで自動チェックを実行し、Playwright MCP でフィルタリングの操作性をブラウザー上で確認しました。今度は、これらの機能を、明確に定義した QA プロセスを持つカスタム エージェントにまとめます。

このレッスンでは、次の内容を学習します。

- カスタム エージェントが、instruction、スキル、MCP ツールとどのように連携するかを確認する。
- 再利用できる品質保証 (QA) プロファイルを作成して確認する。
- QA エージェントを選択し、その結果をフィルタリングの Issue と照らしてレビューする。

## シナリオ

Tailspin Toys では、pull request (PR) を開く前に、要件、コードの品質、自動チェック、テスト カバレッジ、ブラウザーでの動作を、一貫した方法でレビューしたいと考えています。カスタム エージェントを使えば、この QA プロセスを取りまとめ、再利用できるレポートを提供できます。

## カスタム エージェントとは

カスタム エージェントは、Markdown のプロファイルで定義される、Copilot の専門バージョンです。プロファイルには、エージェントの目的、instruction、使用できるツールを記述します。このワークショップでは、`.github/agents/qa.agent.md` に QA の役割を定義し、Copilot CLI で選択します。

これまで使ってきたカスタマイズには、それぞれ異なる役割があります。リポジトリの instruction は、チームの標準を記述します。`quality-checks` スキルは、繰り返し実行するチェックをまとめたものです。Playwright MCP は、ブラウザー ツールを提供します。QA プロファイルは、これらの機能を使って要件を評価し、結果を報告する方法を Copilot に伝えます。これらを置き換えるものではなく、別の会話を必要とするものでもありません。

## QA プロファイルを作成する

機能の PR を開く前に、再利用できる QA プロファイルの作成を Copilot に依頼します。プロファイルには、QA が実行するチェックと、守るべき境界の両方を定義します。

1. Codespace に戻り、フィルタリングの会話が Interactive モードであることを確認します。
2. 既定のエージェントに、新しいカスタム エージェントの作成を依頼します。

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## プロファイルを確認する

新しいエージェントを使う前に、プロファイルをレビューして、Copilot が意図した QA ワークフローと境界を反映していることを確認します。こうすることで、機能の検証だけを望んでいるときに、不完全または広範すぎるエージェントが機能を変更してしまうのを防げます。

1. `/diff` を入力し、`.github/agents/qa.agent.md` を開きます。
2. frontmatter を読みます。`description` は必須です。`name` は省略可能ですが、指定するとエージェントに分かりやすい表示名を付けられます。
3. プロファイルの instruction を読み、QA が要件から始め、リポジトリの instruction に従い、`quality-checks` スキルを実行し、Playwright MCP を使うことを確認します。
4. QA が裏付けとなる証拠を報告し、実装コードを変更する前に確認を求め、変更の commit や pull request の作成を行わないことを確認します。
5. 生成されたプロファイルにこれらの責務や境界が不足している場合は、先へ進む前に、既定のエージェントに修正を依頼します。

## Issue に対して QA を実行する

Copilot CLI は、会話の開始時にプロジェクトのエージェントを読み込みます。プロファイルを作成した後で、同じフィルタリングの会話を再開し、QA を選択します。そうすれば、QA はコンテキストにある Issue と計画時の決定を利用できます。

1. 次のコマンドで、エージェントを有効にします。

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> エージェントを作成したばかりのため、利用可能なエージェントの一覧に表示されない場合があります。エージェントは存在しており、上のコマンドで有効にできます。

2. 次のプロンプトで、QA エージェントに機能のレビューを依頼します。

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. QA エージェントが作業を始めます。
4. 作業が終わったら、提供されたレポートを読みます。

## まとめと次のステップ

ワークフローに、再利用できる専門の役割を追加し、その作業をレビューしました。このレッスンでは、次のことを行いました。

- カスタム エージェントが、instruction、スキル、MCP ツールとどのように連携するかを確認した。
- 再利用できる品質保証プロファイルを作成して確認した。
- QA エージェントを選択し、その結果をフィルタリングの Issue と照らしてレビューした。

これで、実装、スキルの更新、QA プロファイル、テスト、検証レポートが、レビューできる状態になりました。次は、[これらを機能の PR にまとめ、Agent Merge を使います][next-lesson]。

## リソース

- [Copilot CLI 用のカスタム エージェントを作成する][create-agents]
- [カスタム エージェントの構成][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
