---
title: "実践的な開発"
slug: ja-jp/real-world-development
authors:
  - geektrainer
lastUpdated: 2026-09-16
---

現実に近いシナリオ、完成したアプリケーション、共有バックログを使って、ソフトウェア開発ライフサイクル全体で GitHub Copilot を活用します。変更の計画、コードの作成、動作のテスト、pull request のレビュー、エージェントによる作業管理を、繰り返しながら進めます。

## シナリオ

あなたは Tailspin Toys の新任開発者です。Tailspin Toys は、開発者をテーマにしたボードゲームのクラウドファンディングを提供する架空の会社です。チームのバックログは GitHub Issue としてすでに登録されており、すぐに着手できます。バックログには、フィルタリングやページネーションといった機能開発のほか、アクセシビリティやコーディング標準といった品質向上の項目も含まれています。

## 環境を選ぶ

GitHub Copilot は、普段の作業場所で使えます。開発スタイルに合った環境を選んでください。どのワークショップも、専用のセットアップから始まり、共通の Tailspin Toys シナリオを使います。

### [GitHub Copilot CLI][cli]

ターミナル上でエージェント型アシスタントを使います。Plan モードと Autopilot モード、instruction、スキル、カスタム エージェント、Playwright MCP、Agent Merge、実用的なスラッシュ コマンドを扱います。

### [GitHub Copilot app][app]

デスクトップ アプリで、エージェント セッションの並列実行、セッション モードの切り替え、Canvas での共同作業、GitHub Issue と pull request の管理を行います。

### [GitHub Copilot cloud agent][cloud]

GitHub Issue を非同期エージェントに割り当て、作業を指示し、進捗を確認して、エージェントが開く pull request をレビューします。

### [Visual Studio Code][vscode]

Visual Studio Code と GitHub Codespaces で GitHub Copilot を使います。エディターを離れずに、Copilot Chat の agent mode、MCP サーバー、カスタム エージェントを活用できます。

[cli]: cli/
[app]: app/
[cloud]: cloud/
[vscode]: vscode/
