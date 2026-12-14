---
title: "レッスン 10 - まとめと次のステップ"
description: "Copilot CLI のワークフロー、2 つの pull request、再利用できるカスタマイズ、参考資料を振り返ります。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Tailspin Toys の一連のワークフローを通じて、GitHub Copilot CLI を使ってきました。次のことを行いました。

- Codespace を準備し、Copilot CLI をインストールし、プロジェクトを調べ、あらかじめ登録されたフィルタリングの Issue を見つけた。
- 星評価を追加し、転送されたブラウザーで結果を確認して、最初の pull request (PR) を手動でマージした。
- フィルタリングの Issue から始めて、Plan モードでアプローチを定義し、Autopilot モードで構築し、Interactive モードでレビューした。
- カスタム instruction でエージェントをガイドし、既存の `quality-checks` スキルをカスタマイズして、単体テスト、lint、型チェックの実行に使った。
- Playwright Model Context Protocol (MCP) サーバーを追加し、実際のブラウザーでフィルタリングを調べた。
- 品質保証 (QA) カスタム エージェントを作成して選択し、要件、カバレッジ、スキルの結果、ブラウザーでの証拠を評価した。
- フィルタリングの変更全体をレビューし、フィルタリングの PR に Agent Merge を許可した。
- コンテキスト、モデル、共有、任意のクラウドへの委任のためのスラッシュ コマンドを確認した。

## 成果物

このワークショップには、2 つの PR のマイルストーンがあります。それぞれ、更新した `main` から作成した専用のブランチ上にあります。

1. **星評価:** 既存の `starRating` と、評価がないことを明示する状態を、ゲーム カードに表示します。
2. **フィルタリングと品質のワークフロー:** フィルタリングを実装し、instruction を更新して機能に適用し、`quality-checks` のレポートをカスタマイズし、QA プロファイルを作成して、関連するテストを含めます。

フィルタリングの計画から PR を開くまで、同じ会話とブランチを使いました。ワークショップを効率よく進めるために、その作業を 1 つの PR にまとめています。

## さまざまな種類の検証

コードは、自動テスト、自分でのブラウザーの確認、MCP を通じた Copilot のブラウザー探索など、複数の方法で確認しました。`quality-checks` スキルは、単体テスト、lint、型チェックを実行し、新しい形式で報告しました。QA は、それらの結果に、要件とテスト カバレッジのレビューを加えて、PR の前にまとめました。

追加するテストは、本当に不足している部分を埋めるものであるべきです。新しいテストが不要だった QA の実行結果も、正しい場合があります。マージを許可する前に、コードと証拠をレビューし、変更があった場合は、影響を受ける証拠を更新してください。

## ベスト プラクティス

Copilot に与えるコンテキストとツールが、Copilot の作業を左右します。このワークショップでは、instruction を更新し、スキルをカスタマイズし、QA プロファイルを作成し、MCP サーバーを構成しました。これらのカスタマイズは、会話をまたいで再利用し、チームのニーズの変化に合わせて調整してください。instruction は標準を定め、スキルは繰り返し行うタスクを記述し、カスタム エージェントは専門の役割を定義し、MCP サーバーは外部のツールを接続します。エージェントの要約だけでなく、実際の変更とツールの結果をレビューしてください。

タスクに合わせて、**モード**と**モデル**を選びます。構築の前にアプローチを考えるには **Plan**、焦点を絞った変更に自分も関わり続けるには **Interactive**、範囲が明確なタスクには **Autopilot** を使います。日常的な編集には高速なモデルを、複雑な作業にはより高性能なモデルを選びます。

コンテキストは、インフラストラクチャと同じくらい重要です。何を、なぜ、どのように構築したいのかを明確に伝えると、出力が大きく変わります。

## さらに探索する

中心となるワークフローは一通り終わりました。ほかにも、CLI には試す価値のある機能がいくつかあります。

- `/review`: コード レビュー エージェントに、変更の分析を依頼します。
- `/rubber-duck`: 問題を話しながら整理し、別の視点を得ます。
- `/fleet`: 独立したサブタスクを並列に調整して実行します。
- `/worktree`: 別のタスクを分離します。
- `/delegate`: タスクを Copilot cloud agent に送信します。

## 次のステップ

どんなツールも、使い続けることが上達への近道です。実際の業務のコードにも、趣味のコードにも、何年も前から頭にあったのに作らなかった小さなアプリにも使ってみてください。学んだことをチームと共有し、チームの学びからも学びましょう。そして、いつものようにドキュメントも確認してください。

ターミナルから Tailspin Toys を拡張したい場合は、任意の [Foundry Backer Concierge シリーズ][foundry]に進みます。ほかの環境と比較するには、[VS Code ワークショップ][vscode]、[GitHub Copilot app ワークショップ][app]、[Copilot cloud agent ワークショップ][cloud]を参照してください。

## リソース

- [GitHub Copilot CLI について][about-cli]
- [Copilot CLI コマンド リファレンス][cli-reference]
- [Copilot CLI をカスタマイズする][customize-cli]
- [Copilot CLI で pull request を管理する][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
