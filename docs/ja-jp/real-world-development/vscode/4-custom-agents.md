---
title: "演習 4 - カスタムエージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## カスタムエージェントとは

GitHub Copilot の[カスタムエージェント][custom-agents-concept]を使うと、開発ワークフローの特定のタスクや領域に合わせた、専門的な AI アシスタントを作成できます。リポジトリの `.github/agents` フォルダーに Markdown ファイルでエージェントを定義すると、焦点を絞った指示、ベストプラクティス、コーディングパターン、ドメイン固有の知識を Copilot に与え、特定の種類の作業をより効果的に行わせることができます。チームは、専門知識を再利用可能なエージェントにまとめられます。たとえば、[WCAG][wcag] への準拠を徹底するアクセシビリティエージェント、セキュアコーディングの実践に従うセキュリティエージェント、一貫したテストパターンを維持するテストエージェントなどです。

カスタムエージェントは、プロジェクトの `.github/agents` フォルダー、またはグローバルな `~/.copilot/agents` に置いた Markdown ファイルで定義します。各ファイルには、少なくとも `name` と `description` を持つ YAML フロントマターと、それに続く、エージェントの動作、専門知識、指示を定義する Markdown のプロンプトを記述します。

### カスタムエージェントとエージェントスキルの比較

カスタムエージェントと[エージェントスキル][agent-skills-concept]には、論理的に重なる部分があります。どちらも主に Markdown ファイルで定義され、AI に操作の実行方法を伝えます。両者を最も分かりやすく区別するなら、**カスタムエージェント**は作業者で、**スキル**はツールです。

カスタムエージェントは独自のコンテキストウィンドウを持ち、作業の一環として、スキル (さらにはほかのエージェント) を組み合わせて動かすように作られています。このラボでは、アクセシビリティ用のカスタムエージェントが、アクセシビリティのガイドラインに照らしてサイトをレビューして更新します。その作業の中で、プルリクエストのワークフローのスキルや、テストを実行して管理するスキルなどを呼び出すこともできます。

> [!NOTE]
> カスタムエージェントの作成方法に、唯一の「正しい」方法はありません。AI に関するほかのことと同じように、テストと反復を繰り返して、自分の環境とシナリオに合う方法を見つけてください。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/
## シナリオ

Tailspin Toys は、視覚的な能力や好みにかかわらず、すべてのユーザーがクラウドファンディングプラットフォームを利用できるようにすることに取り組んでいます。最近のユーザーからのフィードバックで、現在のダークテーマは、テキストと背景色のコントラストが不十分で読みにくいという声が寄せられています。このアクセシビリティの課題に対応するため、デザインチームから、ユーザーがオンとオフを切り替えられる高コントラストモードの実装が依頼されました。

アクセシビリティは非常に重要なので、できるだけ早く実装したいところです。そこで、カスタムエージェントを使って機能を生成します。

この演習では、次のことに取り組みます。

- 既存のアクセシビリティ用カスタムエージェントをレビューします。
- Copilot Chat のアクセシビリティエージェントを使って、高コントラストモードを実装します。

## アクセシビリティ用カスタムエージェントをレビューする

アクセシビリティ用のカスタムエージェントは、すでに用意されています。内容を確認して、Copilot をどのように方向付けるかを理解しましょう。

codespace に戻り、ターミナルを開いて、アクセシビリティの作業用に `main` から新しいブランチに切り替えます (演習 3 のフィルター機能の PR とは分けておきます)。

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. `.github/agents/accessibility.md` を開きます。
2. YAML フロントマターの `name` フィールドと `description` フィールドを確認します。

> [!CAUTION]
> `name` と `description` を持つフロントマターは、カスタムエージェントに必須です。

3. 続いて、次の内容を示す以降のセクションに目を通します。
   - アクセシブルな Web サイトのコードを生成する際の主な責務。
   - アクセシビリティのベストプラクティス。
   - HTML、CSS、JavaScript のコード例。
   - よくある落とし穴と間違いの一覧。
## Copilot Chat でカスタムエージェントを使う

VS Code は、`.github/agents` で定義されたすべてのカスタムエージェントを、Copilot Chat ビューの下部にあるエージェントのドロップダウンに表示します。カスタムエージェントを選択すると、チャットセッションをそのエージェントの指示とツールに限定できます。

> [!TIP]
> **Copilot Chat を開く**
>
> 以降の演習を始める前に、codespace に戻って Copilot Chat パネルを開き、**New Chat** を選択して新しい会話を始めてください。モードとモデルの選択は演習ごとに異なります。必要な箇所では、各手順で説明します。
1. **Agent** が選択されていない場合は、Chat ビューのエージェントのドロップダウンから **Agent** を選択します。

   ![Chat ビューのエージェントピッカーを示すスクリーンショット。](../../../_images/shared-chat-mode-selector.png)

2. チャットビューの下部にあるエージェントのドロップダウンを選択します (有効なエージェントが表示されます。デフォルトでは **default** です)。
3. 利用可能なエージェントの一覧から **Accessibility agent** を選択します。
4. アクセシビリティエージェントに次のプロンプトを送信します。

    ```plaintext
    Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
    ```

5. Copilot Chat が作業を始めます。コードベースを調査し、変更を提案して、プロジェクトのファイルに編集を適用します。それぞれの編集は、ファイルパスとレビューできる差分とともに、チャット内にインラインで表示されます。
6. 編集が反映されるたびに、**Files changed** インジケーターが更新され、エージェントが変更したファイルの全体を確認できます。

> [!NOTE]
> この処理には、数分かかる可能性があります。Copilot はリポジトリに実際の変更を加えます。作業中に、Astro コンポーネント、CSS、関連するテストなどの既存のファイルを編集します。

この進行中の作業は、次の演習でレビューして方向付けします。

## まとめと次のステップ

このレッスンでは、GitHub Copilot の[カスタムエージェント][custom-agents]を学びました。カスタムエージェントは、特定のタスクや領域に合わせた専門的な AI アシスタントです。カスタムエージェントを使うと、チームの専門知識と標準を再利用可能なエージェントにまとめ、特定の種類の作業を Copilot がより効果的に行えるように導けます。

次のコンセプトを確認しました。

- カスタムエージェントの定義方法。
- Copilot Chat のエージェントモードでのカスタムエージェントの使用。

次は、[エージェントの作業を監視して方向付け][next-lesson]します。変更が行われる様子をレビューしながら、同じセッションにライトモードのトグルを追加します。

## リソース

- [カスタムエージェントについて][custom-agents]
- [IDE でのカスタムエージェントの作成][creating-custom-agents-ide]
- [VS Code のカスタムエージェント][custom-agents-vscode]
- [カスタムエージェントの構成][custom-agents-config]
- [awesome-copilot のカスタムエージェント][awesome-copilot-agents]

---

| [← 前のレッスン: Playwright MCP サーバーで機能をテストする][previous-lesson] | [次のレッスン: エージェントの監視と管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
