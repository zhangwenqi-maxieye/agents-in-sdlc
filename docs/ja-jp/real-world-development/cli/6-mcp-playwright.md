---
title: "レッスン 6 - Playwright MCP で機能を検証する"
description: "Copilot CLI で Playwright MCP を確認または構成し、ブラウザーでフィルタリング機能を調べます。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

ここまでで触れたとおり、コードを書く作業にはコードを書く以外のことも含まれます。データや外部サービスを扱い、Copilot が使える追加の自動化も必要です。そこで登場するのが MCP サーバーです。MCP サーバーを使うと、Copilot は CLI に組み込まれた機能を超えて、より多くのツールやサービスを利用できます。

このレッスンでは、次の内容を学習します。

- Model Context Protocol (MCP) とは何か、Copilot CLI がそれをどう使うかを理解する。
- Playwright MCP サーバーがまだ利用できない場合は、追加する。
- エージェントにブラウザーを操作させ、フィルタリング機能を調べてもらう。

## シナリオ

単体テストやエンドツーエンド テストは重要ですが、UI の更新を検証するには、実際に UI を操作する必要があります。作業中のウェブサイトを、ユーザーと同じように Copilot に使わせることで、変更作業をさらに自動化し、更新が期待どおりに動作するという確信を高められます。

## Model Context Protocol (MCP) とは

[Model Context Protocol (MCP)][mcp-blog-post] は、AI エージェントが外部のツールやサービスと通信するための仕組みです。MCP を使うと、AI エージェントは外部のツールやサービスとリアルタイムに通信できます。これにより、最新の情報にアクセスし、ユーザーに代わって操作を実行できます。

これらのツールやリソースには、MCP サーバーを通じてアクセスします。MCP サーバーは、AI エージェントと外部のツールやサービスの橋渡しをします。MCP サーバーごとに、AI エージェントがアクセスできるツールとリソースのセットが異なります。

広く使われている既存の MCP サーバーには、次のようなものがあります。

- **[GitHub MCP Server][github-mcp]**: GitHub のリポジトリ、Issue、pull request を管理する API へのアクセスを提供します。
- **[Playwright MCP Server][playwright-mcp-server]**: Playwright を使ったブラウザー自動化の機能を提供します。

そのほかにも、多くの MCP サーバーが公開されています。GitHub は、エコシステムの発見しやすさと貢献を促進するために、[MCP レジストリ][mcp-registry]をホストしています。

> [!CAUTION]
> MCP サーバーは、プロジェクトのほかの依存関係と同じように扱ってください。使用する前に、ソース コードを確認し、発行元を検証して、セキュリティへの影響を検討します。

## Playwright MCP サーバーを追加する

Playwright MCP サーバーがまだ利用できない場合は、追加して、Copilot がユーザーと同じようにウェブサイトを操作できるようにします。

> [!NOTE]
> Copilot CLI で Playwright MCP がすでに構成されている場合は、これらのセットアップ手順をスキップして、次のセクションに進みます。

1. Codespace に戻ります。
2. Copilot CLI で次のコマンドを入力し、MCP サーバーの追加ダイアログを開きます。

   ```plaintext
   /mcp add
   ```

3. 名前に `playwright` と入力し、<kbd>Tab</kbd> を押します。
4. <kbd>Enter</kbd> を押してサーバーの種類 **STDIO** を確定し、<kbd>Tab</kbd> を押します。
5. **Command** ダイアログに、次の内容を貼り付けます。

   ```plaintext
   npx -y @playwright/mcp@latest --headless --no-sandbox
   ```

6. <kbd>Control</kbd>+<kbd>S</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>S</kbd> (Windows/Linux) を押して、新しい MCP サーバーを保存します。
7. <kbd>Esc</kbd> を押して、MCP ダイアログを閉じます。

## Copilot に Playwright で機能を調べてもらう

これまでは、機能が期待どおりに動作することを手動で確認していました。今度は、Copilot で使える Playwright MCP サーバーを使って、同じことをしてみましょう。

1. 次のプロンプトで、Playwright MCP サーバーを使って機能を検証するよう Copilot に指示します。

   ```plaintext
   Start the app and use Playwright MCP to check filtering against the issue and our plan. Tell me what works and what doesn't, without making changes. Stop the server you started when you're done.
   ```

> [!NOTE]
> MCP サーバーを使うよう Copilot に指示する必要は、実はありません。通常は、Copilot が自分で判断します。ただし、使うべきものがわかっているなら、方向を示しておくのも良い方法です。結果がより安定し、トークンも少し節約できます。

2. Copilot が、機能の動作を確認するためにブラウザーで実行している各ステップを一覧表示する様子を確認します。
3. レポートを読み、すべてが期待どおりに動作していることを確認します。

Copilot は、サーバーを起動し、Playwright でウェブサイトを操作し、サーバーを停止して、レポートを提供します。

## まとめと次のステップ

おめでとうございます。Copilot CLI から Playwright MCP サーバーを使って、実際のブラウザーで機能を調べることができました。ここまでの内容を振り返ります。

- Model Context Protocol (MCP) とは何か、Copilot CLI がそれをどう使うかを学んだ。
- Playwright MCP サーバーがまだ利用できなかったため、追加した。
- エージェントにブラウザーを操作させ、フィルタリング機能を調べてもらった。

次は、[QA カスタム エージェントを作成し][next-lesson]、スキルとブラウザー ツールを専門的な役割にまとめます。

## リソース

- [MCP とは何か、なぜ誰もが話題にしているのか][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [Copilot CLI に MCP サーバーを追加する][add-mcp]

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[add-mcp]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers
