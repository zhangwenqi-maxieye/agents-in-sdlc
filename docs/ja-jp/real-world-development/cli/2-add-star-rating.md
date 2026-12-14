---
title: "レッスン 2 - 星評価を追加する: 手軽な成果"
description: "Copilot CLI でゲーム カードに小さな変更を加え、転送されたブラウザーで確認し、最初の pull request としてマージします。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Copilot CLI をインストールして会話も試したので、いよいよプロジェクトに最初の変更を加えます。変更は小さなものにします。ゲームのデータにはすでに星評価がありますが、ホーム ページのゲーム カードにはまだ表示されていません。エージェントに表示を依頼し、変更をレビューして、最初の pull request としてマージします。

このレッスンでは、次の内容を学習します。

- フィーチャー ブランチで、目的を絞った Copilot の会話を開始する。
- エージェントにプロジェクトへの小さな変更を依頼する。
- `/diff` で変更をレビューする。
- アプリを実行し、転送されたブラウザーで変更を確認する。
- 最初の pull request を作成してマージする。

## シナリオ

Tailspin Toys の各ゲームには星評価を設定でき、ゲームの詳細ページにはすでに表示されています。一方、ホーム ページのゲーム カードには、タイトル、カテゴリ、発行元、説明しか表示されていません。ウォームアップとして、既存の評価を各カードに表示するようエージェントに依頼します。小さく完結した変更なので、最初のセッションに最適です。

## 会話の構成

**会話**は、Copilot CLI とタスクに取り組む場所です。Copilot app とは異なり、通常の CLI の会話では、専用の worktree は作成されず、ターミナルで現在チェックアウトしているリポジトリと Git ブランチが使われます。保存した会話からは後で同じやり取りに戻れますが、ファイルとブランチは、ディスク上の通常の Git の状態のままです。

会話の中では、次の 3 つが表示されます。自分のプロンプトとエージェントの応答、エージェントがファイルを調べて編集する際のツールの動作、そして `/diff` で確認できる変更です。

## 会話を開始して変更を依頼する

新しい会話を開始して、機能の実装に取りかかります。

1. Codespace に戻ります。
2. 前の手順から引き続きターミナルが開いていない場合は、<kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押します。
3. Copilot が起動していない場合は、次のコマンドで起動します。

   ```bash
   copilot --yolo
   ```

4. スラッシュ コマンド `/new` を入力して <kbd>Enter</kbd> を押し、新しいセッションを開始します。
5. 次のプロンプトで変更を依頼します。

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

Copilot はプロジェクトを調べ、ゲームの詳細を表示しているファイルを特定して、必要なコードを作成します。これで、Copilot CLI を使った新機能を追加できました。

## 差分をレビューする

AI が生成した変更は、たとえ小さなものでも、マージする前にレビューが必要です。Copilot CLI 上で、そのまま変更内容を確認しましょう。

1. `/diff` を入力し、変更されたすべてのファイルを確認します。
2. 評価がある場合はゲーム カードに数値の評価が表示され、`starRating` が `null` の場合は `No rating yet` と表示されることを確認します。
3. テストが両方の状態をカバーしていることを確認します。
4. Copilot が実行したチェックの結果を確認し、失敗があれば修正を依頼します。
5. レビューが終わったら、<kbd>Esc</kbd> を押して差分画面を閉じます。

> [!NOTE]
> Copilot は、あらゆる生成 AI ツールと同様に、決定論的ではなく確率的に動作するため、生成されるコードは毎回異なる場合があります。実装が完全に一致することを求めず、動作をレビューしてください。

## 変更を確認する

コードを読んだだけで、動作すると決めつけてはいけません。Copilot にウェブサイトを起動してもらい、Codespaces が転送するブラウザーで、更新されたユーザー インターフェイス (UI) を確認します。

1. Copilot にアプリの起動を依頼します。

   ```plaintext
   Start the app so I can inspect the star-rating change in my browser. Tell me the URL and leave the server running.
   ```

2. ポート `4321` が利用可能になったと Codespaces が通知したら、**Open in Browser** を選択します。
3. ゲーム カードに 5 段階の評価が表示されることを確認します。
4. Copilot に戻り、起動したサーバーの停止を依頼します。

   ```plaintext
   Stop the development server you started.
   ```

## 最初の pull request を作成してマージする

機能ができあがりました。新しいコードをプロジェクトにマージするために、pull request (PR) を作成します。

1. 既定のエージェントに、変更の commit を依頼します。

   ```plaintext
   Commit the reviewed star-rating changes with an appropriate commit message.
   ```

2. `/pr create` を入力します。Copilot CLI は、PR の作成時に既存の commit を push し、PR の URL を表示します。
3. <kbd>Command</kbd> (Mac) または <kbd>Ctrl</kbd> (Windows/Linux) を押しながら、Copilot CLI が表示した URL を選択して PR を開きます。
4. 変更されたファイルとチェックを確認します。
5. 準備ができたら、**Merge pull request** を選択し、マージを確定します。
6. Codespace に戻り、`/exit` で Copilot CLI を終了します。
7. ローカルの `main` を更新します。

   ```bash
   git checkout main
   git pull
   ```

## まとめと次のステップ

おめでとうございます。GitHub Copilot CLI を使って、最初の変更をリリースできました。具体的には、次のことを行いました。

- フィーチャー ブランチで、目的を絞った Copilot の会話を開始した。
- エージェントに、ゲーム カードへの小さな変更を指示した。
- `/diff` で変更をレビューした。
- アプリを実行し、転送されたブラウザーで星評価を確認した。
- 最初の pull request を作成してマージした。

次は、[フィルタリングの Issue から始めて、Plan モードと Autopilot モードを使い][next-lesson]、より大きな機能を構築します。

## リソース

- [GitHub Copilot CLI について][about-copilot-cli]
- [Copilot CLI コマンド リファレンス][cli-reference]

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
