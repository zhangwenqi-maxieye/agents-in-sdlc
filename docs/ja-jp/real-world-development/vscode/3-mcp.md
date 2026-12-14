---
title: "演習 3 - Playwright MCP サーバーで機能をテストする"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: エージェントモード][previous-lesson] · [次のレッスン: カスタムエージェント →][next-lesson]

エージェントモードで、フィルター機能を構築しました。プルリクエストを作成する前に、ブラウザーで実際に動作することを確認しましょう。アプリを自分で操作して確かめる代わりに、**Playwright MCP サーバー**を接続し、Copilot に実際のブラウザーを操作させて機能をテストします。その後、ブランチを公開してプルリクエストを作成します。

この演習では、次のことに取り組みます。

- Model Context Protocol (MCP) とは何か、MCP サーバーが新しいツールで Copilot を拡張する仕組みを学びます。
- Playwright MCP サーバーをワークスペースに追加します。
- Copilot にその Playwright MCP サーバーを使わせて、ブラウザーでフィルター機能を手動でテストします。
- ブランチを公開し、フィルター機能の作業のプルリクエストを作成します。

## Model Context Protocol (MCP) とは

エージェントモードは、エディターの外に手を伸ばせるようになると、はるかに強力になります。Model Context Protocol (MCP) は、Copilot がそれを実現するための仕組みで、エージェントが外部のツールやサービスと通信するための標準的な方法です。

![エージェントモードの内部の仕組みと、コンテキスト、LLM、ツール (MCP サーバーや VS Code 拡張機能が提供するツールを含む) とのやり取りを示す図](../../../_images/ex1-mcp-diagram.png)

[Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) は、AI エージェントが外部のツールやサービスと通信するための方法を提供します。MCP を使うと、AI エージェントは外部のツールやサービスとリアルタイムで通信できます。これにより、(リソースを使って) 最新の情報にアクセスし、(ツールを使って) ユーザーに代わって操作を実行できます。

これらのツールやリソースには、MCP サーバーを通じてアクセスします。MCP サーバーは、AI エージェントと外部のツールやサービスの間の橋渡しとして機能します。MCP サーバーは、AI エージェントと外部ツール (既存の API や NPM パッケージなどのローカルツール) の間の通信を管理します。それぞれの MCP サーバーは、AI エージェントがアクセスできる、異なるツールとリソースのセットを表します。

よく使われる既存の MCP サーバーには、次のようなものがあります。

- **[GitHub MCP サーバー](https://github.com/github/github-mcp-server)**: GitHub リポジトリを管理するための API 群へのアクセスを提供します。AI エージェントは、新しいリポジトリの作成、既存リポジトリの更新、Issue やプルリクエストの管理などの操作を実行できます。
- **[Playwright MCP サーバー](https://github.com/microsoft/playwright-mcp)**: Playwright を使ったブラウザー自動化の機能を提供します。AI エージェントは、Web ページへの移動、フォームへの入力、ボタンの選択などの操作を実行できます。

ほかにも、さまざまなツールやリソースへのアクセスを提供する MCP サーバーが数多くあります。GitHub は、エコシステムの発見しやすさと貢献を促進するために、[MCP レジストリ](https://github.com/mcp)をホストしています。

> [!CAUTION]
> セキュリティに関しては、MCP サーバーを、プロジェクト内のほかの依存関係と同じように扱ってください。MCP サーバーを使う前に、ソースコードを慎重に確認し、公開元を検証して、セキュリティへの影響を検討します。信頼できる MCP サーバーだけを使い、機密性の高いリソースや操作へのアクセスを許可する際は注意してください。
## MCP の構成を確認する

`.vscode/mcp.json` ファイルは、この VS Code ワークスペースで利用できる MCP サーバーを構成します。

1. codespace で `.vscode/mcp.json` を開きます。
2. `github` サーバーがすでに構成されていることを確認します。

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

この `github` エントリはプロジェクトテンプレートに含まれており、前の演習で Copilot が Issue のバックログを読み取れたのはこのためです。[リモートの GitHub MCP サーバー][remote-github-mcp-server]を使うので、ローカルにインストールするものはありません。VS Code が HTTP 経由で接続し、Copilot が初めてそのツールを使うときに GitHub で認証します。

## Playwright MCP サーバーを追加する

次に、2 つ目のサーバーを追加します。[Playwright MCP サーバー][playwright-mcp-server]は、Copilot が操作できるブラウザーを提供します。これは、機能のテストにまさに必要なものです。

1. `.vscode/mcp.json` で、`github` と並べて `playwright` エントリを追加し、ファイルを次のようにします。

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

2. ファイルを保存します。

リモートの `github` サーバーとは異なり、`playwright` は**ローカル**のサーバーです。VS Code が `npx @playwright/mcp@latest` を実行して、お使いのマシン上で起動します。`--headless` フラグは、Playwright にウィンドウを表示せずにブラウザーを実行させます。画面を表示できるデスクトップがない codespace では、このフラグが必要です。

> [!NOTE]
> Tailspin Toys プロジェクトは、エンドツーエンドテストにすでに Playwright を使っているため、Playwright が必要とするブラウザーは通常インストール済みです。後で Copilot がブラウザーが見つからないと報告した場合は、`npx playwright install chromium` を実行させて、もう一度試してください。

## サーバーを起動して信頼する

VS Code は MCP サーバーを**オンデマンド**で起動します。Copilot が初めてそのサーバーのツールを必要としたときに、VS Code がサーバーを起動し、信頼するかどうかを確認します。

1. `.vscode/mcp.json` の `playwright` エントリの上に、**Start** アクションが表示されます。これを選択すると、サーバーをすぐに起動して、構成が正しいことを確認できます。
2. サーバーを信頼するかどうかの確認が表示された場合は、構成を確認し、信頼を選択してサーバーを起動できるようにします。

手動での起動は省略できます。省略した場合は、次の手順で Copilot が初めてそのツールを必要としたときに、VS Code がサーバーを起動し、信頼するかどうかを確認します。

## フィルター機能をテストする

[Playwright MCP サーバー][playwright-mcp-server]は、Copilot が操作できる実際のブラウザーを提供します。作業内容を確認するためにアプリを自分で操作する代わりに、エージェントがページを開き、移動し、フィルターを適用して、結果を報告し、見た内容を要約します。会話を離れずに、機能が期待どおりに動作するかを確認する、最も手早い方法です。

内部では、Playwright MCP サーバーは、スクリーンショットではなくページの[アクセシビリティツリー][playwright-mcp-server]を使って動作します。つまり、エージェントは支援技術と同じように、構造化されラベル付けされた要素 (ボタン、リンク、リスト項目) をもとに判断します。そのため、簡単な機能確認が、簡易なアクセシビリティの確認も兼ねます。

サーバーを接続し、アプリが実行されている状態で、先ほど構築したフィルター機能を試すよう Copilot に依頼します。

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot は Playwright MCP サーバーを通じてブラウザーを起動し、各手順を実行して、結果を報告します。その要約を、Issue の受け入れ基準と照らし合わせて読んでください。おかしな点があれば、追加で質問するか、プルリクエストを作成する前にコードを修正させます。

> [!NOTE]
> このテストでは、アプリが `http://localhost:4321` で実行されている必要があります。開発サーバーを停止した場合は、プロンプトを送信する前にもう一度起動してください。Copilot が初めて Playwright MCP サーバーを使うときは、ブラウザーのダウンロードが必要になる場合があります。ブラウザーが見つからないと報告された場合は、`npx playwright install chromium` を実行させて、もう一度試してください。

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
## ブランチを公開してプルリクエストを作成する

機能が動作することを確認できたので、チームがレビューできるようにプルリクエスト (PR) を作成します。最初の手順は、`filtering-vscode` ブランチの公開です。

1. codespace の **Source Control** パネルに移動し、Copilot が加えた変更を確認します。
2. **+** アイコンを選択して、変更をステージします。
3. **Sparkle** ボタンを使って、コミットメッセージを生成します。

   ![加えられた変更を表示している Source Control パネルのスクリーンショット](../../../_images/ex3-source-control-changes.png)

4. **Publish** を選択して、ブランチをリポジトリにプッシュします。

## プルリクエストを作成する

プルリクエストは、github.com や GitHub コマンドラインインターフェイス (CLI) など、いくつかの方法で作成できます。ただし、すでに GitHub Copilot を使っているので、PR の作成も任せましょう。Copilot は、関連する Issue を見つけて、その Issue と関連付けた PR を作成できます。

1. Copilot Chat パネルに移動し、**New Chat** を選択して新しいセッションを始めます。
2. Copilot が GitHub ツールを使えるように、エージェントのドロップダウンで **Agent** が選択されていることを確認します。
3. PR の作成を Copilot に依頼します。

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. 必要に応じて **Continue** を選択し、情報の収集と操作の実行に必要なタスクを Copilot に許可します。初めて GitHub ツールを使うときは、GitHub での認証を求められる場合があります。その場合は、プロンプトに従って許可してください。
5. Copilot が Issue を検索し、適切な Issue を見つけて、PR を作成する様子を確認します。
6. Copilot が生成したリンクを選択してプルリクエストをレビューします。ただし、**まだマージしないでください**。

## まとめと次のステップ

おめでとうございます。この演習では、次のことに取り組みました。

- Model Context Protocol (MCP) とは何か、MCP サーバーが新しいツールで Copilot を拡張する仕組みを学びました。
- Playwright MCP サーバーをワークスペースに追加しました。
- 公開する前に、ブラウザーでフィルター機能を手動でテストするために使いました。
- ブランチを公開し、フィルター機能の作業のプルリクエストを作成しました。

MCP サーバーを使って機能を*テスト*しましたが、MCP は Copilot を拡張する方法の 1 つにすぎません。次は、アクセシビリティのレビューのような特定のタスクを効率化するために、[カスタムエージェントを作成][next-lesson]します。

## リソース

- [MCP とは何か、なぜ誰もが話題にしているのか][mcp-blog-post]
- [Microsoft Playwright MCP サーバー][playwright-mcp-server]
- [GitHub MCP サーバー][github-mcp-server]
- [GitHub MCP レジストリ][mcp-registry]
- [VS Code の MCP サーバー][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
