---
title: "演習 2 - Copilot エージェントモードで新機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

アプリケーションのごく単純な更新でも、通常は複数のファイルの更新と、テストの実行などの操作が必要です。開発者の作業は、必要なファイルをすべて探し出し、変更を加え、テストを実行し、デバッグして、見落としたファイルを突き止め、また更新する、という繰り返しになりがちです。

そこで役立つのが Copilot エージェントモードです。

Copilot エージェントモードは、IDE でより自律的に動作するように作られています。開発者と同じように、まず既存のプロジェクト構造を調べ、必要な更新を行い、テストなどのタスクを実行して、見つかった誤りを自動的に修正します。エージェントモードを使ってサイトに新機能を導入する方法を見ていきましょう。

> [!NOTE]
> 名前は似ていますが、エージェントモードとクラウドエージェントは、異なる体験のために作られています。エージェントモードは IDE 内でタスクを実行するため、素早いフィードバックと対話が可能です。クラウドエージェントはペアプログラマーとして設計されており、チームの一員のように非同期で作業し、Issue やプルリクエストを通じてやり取りします。

この演習では、次のことを学びます。

- Copilot エージェントモードが、プロジェクトを調査し、関連するファイルを特定して、連携した変更を加える方法。
- GitHub Copilot エージェントモードが、UI とデータ層にまたがる新機能を実装する方法。
- コードベースにマージする前に、Copilot エージェントモードが生成した変更とテストをレビューする方法。

## シナリオ

ゲームの一覧が増えるにつれて、ユーザーがカテゴリと出版社で絞り込めるようにしたくなります。前の演習で publishers ヘルパーはすでに追加しました。ここでは、残りのデータ層、UI、テストの作業を、Copilot エージェントモードで仕上げます。

## Tailspin Toys の Web サイトを実行する

変更を加える前に、Tailspin Toys の Web サイトを見て、現在の機能を把握しましょう。

この Web サイトは、開発者向けのテーマを持つボードゲームのクラウドファンディングプラットフォームです。ユーザーはゲームを一覧表示し、詳細を確認できます。Web サイトは単一の Astro アプリで、ビルド時にページを静的 HTML としてレンダリングします。各ページは、フロントマターで Drizzle ORM を通じてローカルの SQLite データベースに直接クエリを実行します。別のバックエンド API やクライアント側の UI フレームワークはありません。再利用可能なデータアクセスヘルパーは `src/lib/` にあり、対話的な動作は、標準の DOM API を使った、範囲の小さい Astro の `<script>` で追加します。

### Web サイトを起動する

Web サイトを簡単に実行できるように、単一の Astro 開発サーバーを起動する `npm run dev` タスクが用意されています。GitHub Codespace では、次の手順で実行できます。

1. codespace に戻ります。前の演習の後は `main` に戻っているはずです。
2. <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押して、Codespace 内で新しいターミナルウィンドウを開きます。
3. このフィルター機能の作業用に、新しいブランチを作成して切り替えます。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 次のコマンドを実行して Web サイトを起動します。

   ```bash
   npm run dev
   ```

   Astro 開発サーバーの準備が整うと、次のように URL を示すバナーが表示されます。

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> `http://localhost:4321` をブラウザーウィンドウで開くよう促すダイアログボックスが表示された場合は、**x** を選択して閉じます。

5. <kbd>Command</kbd> (Mac) または <kbd>Ctrl</kbd> (Windows/Linux) を押しながら、ターミナルに表示された Astro サーバーのアドレス `http://localhost:4321` を選択して、Web サイトを開きます。

> [!NOTE]
> codespace を使っている場合、Codespace のターミナルに表示された localhost の URL へのリンクを選択すると、自動的に `https://<your-codespace-name>-4321.app.github.dev/` にリダイレクトされます。これは codespace へのプライベートなトンネルで、codespace が Web サーバーをホストしています。

### Web サイトを確認する

Web サイトが実行されたら、その機能を確認できます。Web サイトの主な機能は次のとおりです。

- **ホームページ**: ボードゲームの一覧を、タイトル、画像、説明とともに表示します。
- **ゲーム詳細ページ**: ゲームを選択すると詳細ページに移動し、タイトル、説明、出版社、カテゴリなど、ゲームの詳しい情報を確認できます。

## Copilot とバックログを確認する

> [!TIP]
> **Copilot Chat を開く**
>
> 以降の演習を始める前に、codespace に戻って Copilot Chat パネルを開き、**New Chat** を選択して新しい会話を始めてください。モードとモデルの選択は演習ごとに異なります。必要な箇所では、各手順で説明します。
Web サイトの初期実装は動作しますが、新しい機能を追加して改善したいと考えています。まず、バックログを確認しましょう。テンプレートからプロジェクトを設定したときに、Issue のバックログが自動的に作成されています。GitHub Copilot に、その項目を表示してもらいます。

1. Chat ビューのエージェントのドロップダウンから **Agent** を選択します。**Agent** エージェントは、ファイルをまたぐ変更の計画と実装、ターミナルコマンドの実行、ツールの呼び出しを自律的に行います。

   ![Chat ビューのエージェントピッカーを示すスクリーンショット。](../../../_images/shared-chat-mode-selector.png)

2. 利用可能なモデルの一覧から **Claude Sonnet 4.5** を選択します。

> [!CAUTION]
> このワークショップの作成者は、特定のモデルを推奨しているわけではありません。ワークショップの作成時に Claude Sonnet 4.5 を使ったため、手順に記載しています。受け取るコードの提案がおおむね一貫し、良い体験になることを期待しています。ただし、LLM は確率的に動作するため、受け取る提案がワークショップの記載と異なる場合があります。これは正常であり、想定されたことです。

> [!NOTE]
> LLM は確率的に動作するため、Copilot が別の MCP コマンドを使う場合があります。それでも、タスクは完了できるはずです。

3. 次のプロンプトを Copilot に送信して、Issue のバックログについて尋ねます。

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```
4. **Continue** を選択して、すべての Issue を一覧表示するコマンドを実行します。
5. 生成された Issue の一覧を確認します。

Copilot が、ユーザーにとって最も役立つと考える項目をもとに、優先順位まで付けてくれたことに注目してください。

## 指示ファイルを確認する

エージェントにコードを生成させる前に、作業のコンテキストとして Copilot に渡す指示ファイルを確認しておきましょう。ここでは、Web サイトに機能を追加する際の進め方のコンテキストを含む[ユーザーインターフェイス (UI)](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md) ファイルを利用します。

1. codespace で、`.github/instructions/ui.instructions.md` に移動します。
2. 機能を追加する際の進め方に関する全体的なガイダンスを確認します。ガイダンスには次の内容が含まれます。
   - アーキテクチャの概要。
   - コンポーネント設計、テスト容易性、アクセシビリティの原則。
   - 次のようなさまざまなファイルの種類向けの、個別の指示ファイルへのリンク。
     - Astro
     - Tailwind CSS
     - Drizzle

> [!TIP]
> 指示ファイルでは、ほかの指示ファイルやプロジェクト内のファイルを参照できます。パスは、指示ファイルの場所からの相対パスです。これにより、再利用、複雑な指示を小さく扱いやすい単位への分割、例やテンプレートの提供ができます。

## フィルター機能を実装する

フィルター機能を完成させるには、アプリケーションに対して少なくとも 3 つの更新が必要です。

- データ層 (`src/lib/`) に、残りのフィルターロジックを追加または改善する。
- フィルターの動作に対するテストを追加または更新する。
- ゲーム一覧ページを更新して、フィルター UI を導入する。

さらに、すべてをコードベースにマージする前に、テストを実行して成功させる必要があります。Copilot エージェントモードなら、これらのタスクを代行できます。機能を追加しましょう。

1. Copilot との現在の会話を続けることも、**New Chat** を選択して新しい会話を始めることもできます。
2. **Add Context**、**Instructions** の順に選択し、指示ファイルとして **ui** を選択します。

   ![UI 指示ファイルの選択例を示すスクリーンショット](../../../_images/ex3-select-instructions-file.png)

3. Chat ビューのエージェントのドロップダウンで、**Agent** が引き続き選択されていることを確認します。

   ![Chat ビューのエージェントピッカーを示すスクリーンショット。](../../../_images/shared-chat-mode-selector.png)

4. モデルとして **Claude Sonnet 4.5** が引き続き選択されていることを確認します。
5. 次のプロンプトを使って、バックログの関連する Issue に基づいて機能を実装するよう Copilot に依頼します。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Copilot が、まずプロジェクトを調査し、目的の機能に関連するファイルを探す様子を確認します。データ層のヘルパーと UI、そしてテストが見つかるはずです。その後、ファイルの変更とテストの実行を始めます。

   ![Copilot がプロジェクトファイルを調査している様子を示すスクリーンショット](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot は、プロジェクトの調査、ファイルの変更、テストの実行など、いくつかのタスクを行います。タスクとコードベースの複雑さによっては、数分かかる場合があります。その間、コードエディターに **Keep** ボタンと **Undo** ボタンが表示されることがあります。Copilot の作業が完了すると、すべての変更に対する **Keep** と **Undo** が表示されるため、作業中に選択する必要はありません。

7. Copilot のプロンプトに従い、**Continue** を選択してテストを実行します。

   ![テストの実行に同意するかどうかを確認するダイアログが Copilot Chat ペインに表示されているスクリーンショット](../../../_images/ex3-agent-mode-run-tests.png)

8. 途中で一時停止したり、テストが失敗したりすることがあります。それでも問題ありません。Copilot は、コード生成とテストを繰り返しながら、エラーが検出されなくなるまでタスクを進めます。

   ![Copilot エージェントモードの完了したチャットセッションを示すスクリーンショット](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 生成されたコードに問題がないか確認します。

> [!CAUTION]
> Copilot やその他の AI ツールが生成したコードは、必ずレビューしてください。

10. Web サイトを実行しているブラウザーに戻り、新しい機能を試します。
11. すべてが動作することを確認し、コードをレビューしたら、Copilot Chat ウィンドウで **Keep** を選択します。

## まとめと次のステップ

おめでとうございます。この演習では、GitHub Copilot エージェントモードを使って、Tailspin Toys の Web サイトに新しい機能を追加する方法を確認しました。次のことを学びました。

- GitHub Copilot エージェントモードは、UI とデータ層にまたがる新機能を実装できます。
- Copilot エージェントモードは、プロジェクトを調査し、関連するファイルを特定して、連携した変更を加えることができます。
- コードベースにマージする前に、Copilot エージェントモードが生成した変更とテストをレビューします。

次は、[Playwright MCP サーバーで機能をテスト][next-lesson]し、そのプルリクエストを作成します。

### ボーナス演習 – ページングを実装する

ゲームの一覧が増えると、ページングが必要になります。この演習で学んだスキルを使い、サイトにページングを実装するよう Copilot にプロンプトを送信してください。コードについては、次の点を考慮してください。

- 既存の指示ファイルを使うなど、既存のベストプラクティスに従います。
- ページングの実装方法を検討します。ユーザーがページサイズを選択できるようにするか、固定にするかを決めます。
- プロンプトを作成するときは、希望どおりの実装を Copilot が作成できるよう、必要なガイダンスを伝えます。
- GitHub Copilot と反復する必要があるかもしれません。変更を依頼し、コンテキストを提供してください。これは Copilot を使うときの通常の流れです。

## リソース

- [Copilot の ask、edit、agent モード: 機能と使い分け][choose-mode]
- [VS Code のエージェントモード][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
