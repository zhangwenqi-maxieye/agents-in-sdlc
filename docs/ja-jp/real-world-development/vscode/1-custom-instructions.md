---
title: "演習 1 - カスタム指示 (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: エージェントモード →][next-lesson]

生成 AI を使うときは、コンテキストが重要です。特定の方法で作業する必要がある場合や、Copilot に伝えておくべき背景情報がある場合は、そのコンテキストを確実に届ける必要があります。Copilot に特定のコンテキストを共有する方法はいくつかあります。中でも重要なのが[指示ファイル][instruction-files]で、コード生成に関するガイダンスを提供するために使います。

この演習では、次のことに取り組みます。

- リポジトリのカスタム指示と、パスを限定した指示ファイルを通じて、プロジェクト固有のコンテキスト、コーディングガイドライン、ドキュメント標準が Copilot にどのように届くかを確認します。
- *現在の*指示がある状態で、フィルター機能の最初のデータ層 (publishers ヘルパー) を生成します。
- `.github/copilot-instructions.md` にリポジトリ全体の新しい標準を追加します。
- 同じプロンプトを再実行し、生成されるコードが新しい標準に従う様子を確認します。
- 次の演習で Copilot が更新後のガイダンスを使えるように、指示の更新とフィルター機能の一部を `main` にコミットします。

> [!CAUTION]
> 生成されるコードが、設定した標準から外れることがあります。Copilot の出力は非決定的です。この演習の目的は、指示を更新した後に動作が変化する*傾向*を確認することであり、出力を一字一句そろえることではありません。

## 指示ファイル

### シナリオ

ほかの優れた開発チームと同じく、Tailspin Toys にも開発手法に関するガイドラインと要件があります。たとえば次のとおりです。

- データ層には必ずユニットテストを用意する。
- UI はダークモードで、モダンな印象にする。
- コードには、TSDoc ドキュメントコメントの形式でドキュメントを追加する。
- 各ファイルの先頭に、そのファイルの役割を説明するコメントブロックを追加する。

指示ファイルを使うと、これらの慣行に沿って Copilot が作業するために必要な情報を渡せます。

### カスタム指示

カスタム指示を使うと、Copilot にコンテキストと好みを伝えられるため、Copilot がコーディングスタイルや要件をよりよく理解できます。これは強力な機能で、より適切な提案やコードスニペットを得るために Copilot を方向付けるのに役立ちます。好みのコーディング規約やライブラリ、コードに含めたいコメントの種類まで指定できます。リポジトリ全体向けの指示のほか、特定の種類のファイル向けに、タスク単位のコンテキストとして指示を作成することもできます。

指示ファイルには 2 種類あります。

- `.github/copilot-instructions.md` は、リポジトリに対する**すべて**のリクエストで Copilot に送信される単一の指示ファイルです。このファイルには、ほとんどのチャットや CLI のリクエストに関係するプロジェクトレベルの情報を記述します。たとえば、使用している技術スタック、構築中のものの概要、ベストプラクティス、そのほかの全体向けガイダンスなどです。
- `.github/instructions/*.instructions.md` ファイルは、特定のタスクやファイルの種類向けに作成できます。特定の言語 (TypeScript や Astro など) のガイドラインや、UI コンポーネントや新しいユニットテスト群の作成といったタスクのガイドラインを提供するために使います。

> [!NOTE]
> IDE で作業している場合、指示ファイルが使われるのは Copilot Chat でのコード生成のみです。コード補完や次の編集の提案では使われません。
>
> Copilot Chat、Copilot CLI、Copilot クラウドエージェントは、コードを生成するときに、リポジトリレベルのファイルと (`applyTo` フロントマターを持つ) `*.instructions.md` ファイルの両方を使います。
>
> さらに、Copilot は AGENTS.md や CLAUDE.md ファイルなど、[ほかの標準を使った指示ファイルにも対応しています][custom-instructions-support]。

### 指示ファイルを管理するためのベストプラクティス

指示ファイルの作成について詳しく取り上げることは、このワークショップの範囲を超えます。ただし、サンプルプロジェクトの例は、代表的なアプローチを示しています。大まかには次のとおりです。

- `copilot-instructions.md` の指示は、構築中のものの説明、プロジェクトの構造、全体のコーディング標準といった、プロジェクトレベルのガイダンスに絞ります。
- `*.instructions.md` ファイルは、ファイルの種類 (ユニットテスト、Astro コンポーネント、データ層など) や特定のタスク向けの指示に使います。
- 自然な言葉で書き、ガイダンスを明確にします。コードがどうあるべきか (そして、どうあるべきでないか) の例を示します。

AI の使い方が 1 つに決まっていないのと同じで、指示ファイルの作り方にも決まった方法はありません。試行錯誤を通じて、プロジェクトに最適な方法を見つけてください。

> [!TIP]
> GitHub Copilot を使うプロジェクトには、充実した指示ファイルのコレクションを用意することをお勧めします。このプロジェクトの指示ファイルを見ると、[UI の更新][ui-instructions]や [Astro][astro-instructions] など、さまざまなタスク向けのファイルがあることに気付くはずです。
>
> Copilot に指示ファイルを生成させることもできます。方法はサーフェスごとに異なります (たとえば、VS Code では **Configure Chat → Generate Agent Instructions**、Copilot CLI では `/init`)。使っているサーフェスのレッスンで、必要な箇所に説明があります。
>
> テンプレートや出発点を探している場合は、指示ファイルやカスタムエージェントなどのリソースが豊富にある [awesome-copilot][awesome-copilot] を参照してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
## このプロジェクトのカスタム指示ファイルを確認する

このリポジトリに含まれている指示ファイルを読んでみましょう。中心となる `copilot-instructions.md` が 1 つと、さまざまなタスク向けの `*.instructions.md` ファイルがあります。エディターまたは GitHub の Web UI で開いてください。

1. `.github/copilot-instructions.md` を開きます。
2. ファイルの内容を確認します。プロジェクトの簡単な説明のほか、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションがあることに注目してください。**Code standards** の中には、入れ子になった **GitHub Actions Workflows** のガイダンスもあります。これらは、Copilot とのあらゆるやり取りに適用されます。
3. `.github/instructions` フォルダーを開いて、中を見てみます。Astro ファイル、Drizzle データ層、テストなどの指示があることに注目してください。
4. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドに注目してください。これは、指示を適用するファイルを決める glob (リポジトリルートからの相対パス) を設定します。ここでは、あらゆる TypeScript のテストファイル (たとえば `**/*.test.ts` に一致するファイル) が対象になります。
5. このプロジェクトのユニットテスト作成に固有の指示を確認します。
6. 最後に、`.github/instructions/drizzle.instructions.md` を開いて、末尾までスクロールします。ほかの指示ファイル (`unit-tests.instructions.md` など) やプロジェクト内の既存ファイルへのリンクがあることに注目してください。これにより、大きな指示のセットを小さな再利用可能なファイルに分割したり、コード生成時に従うべき例を Copilot に示したりできます (ここでのパスは、リポジトリルートではなく指示ファイルからの相対パスです)。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションには、プロジェクトのコーディング標準が記載されていますが、コード内のドキュメントはまだ必須になっていません。次の手順で、TSDoc ドキュメントコメントとファイル先頭のコメントヘッダーに関するルールを追加します。
## 変更用のブランチを作成する

ベストプラクティスに従い、変更用のブランチを作成しましょう。

1. 前の演習で使った codespace に戻ります。
2. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して、新しいターミナルを開きます。
3. 新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions
   ```

## 指示を更新する*前*に Copilot Chat を使う

> [!TIP]
> **Copilot Chat を開く**
>
> 以降の演習を始める前に、codespace に戻って Copilot Chat パネルを開き、**New Chat** を選択して新しい会話を始めてください。モードとモデルの選択は演習ごとに異なります。必要な箇所では、各手順で説明します。
カスタム指示の効果を確認するため、まず現在の指示ファイルがある状態でプロンプトを送信します。その後、指示を更新して同じプロンプトを送信し、違いを確認します。

1. Copilot が必要なコンテキストだけを取得できるように、前の演習から開いているエディターのタブを閉じます。
2. ヘルパーを置く場所を Copilot が把握できるように、`src/lib/publishers.ts` を開きます。
3. Copilot がファイルの変更を適用できるように、Chat ビューのエージェントのドロップダウンから **Agent** を選択します。

   ![Chat ビューのエージェントピッカーを示すスクリーンショット。](../../../_images/shared-chat-mode-selector.png)

4. 次のプロンプトを送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot はプロジェクトを調査してコードの更新を適用します。多くの場合、ヘルパーファイルとそのテストの両方が対象になります。
6. 提案されたヘルパーが、第 1 引数に `db` クライアントを受け取り、型付きの publishers の配列を返す型付き関数になっていることに注目してください。これは、`.github/instructions/drizzle.instructions.md` (`src/lib/*.ts` に適用されます) のデータ層の規約に基づいています。
7. 提案されたコードに、TSDoc ドキュメントコメントとファイル先頭のコメントヘッダーが**ない**ことに注目してください。

> [!CAUTION]
> Copilot は確率的に動作するため、指示がなくてもドキュメントコメントを追加する場合があります。その場合でも問題ありません。ポイントは、指示を更新した後に*一貫性*が向上することです。

## リポジトリの新しい標準を追加する

前述のとおり、`.github/copilot-instructions.md` は、プロジェクトレベルの情報を Copilot に提供するためのファイルです。コードの提案を改善するために、リポジトリのコーディング標準を記述しておきましょう。

1. `.github/copilot-instructions.md` をもう一度開きます。
2. 27 行目付近にあるはずの **Code formatting requirements** セクションを探します。プロジェクトのコーディング標準が記載されている一方で、コード内のドキュメントに関するルールがまだないことに注目してください。生成されたヘルパーにドキュメントコメントがなかったのは、このためです。
3. Copilot にファイル先頭のコメントヘッダーと TSDoc ドキュメントコメントを追加させるため、既存の標準のすぐ下に次の Markdown を追加します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで見たとおり、指示ファイルは、全体向けのガイダンスとしてリポジトリレベル (`.github/copilot-instructions.md`) に作成することも、特定の言語、ファイルの種類、タスク向けの `*.instructions.md` ファイルとして作成することもできます。今追加したドキュメントコメントのルールのような、プロジェクト全体の標準は、リポジトリレベルのファイルに記述するのが適切です。
## プロンプトを再実行して変化を確認する

1. Copilot Chat に戻り、**New Chat** を選択してバッファーをクリアします。
2. Copilot が正しいファイルに注目できるように、`src/lib/publishers.ts` をもう一度クリックします。
3. 先ほどと**同じプロンプト**を送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 提案されたファイルの先頭に、次のようなコメントブロックが追加されていることに注目してください。

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. 提案された関数に、次のような TSDoc コメントが含まれるようになったことに注目してください。

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

Copilot が新しいプロジェクト標準に従い、それを実際のコードに適用するように方向付けられました。このコードは、次の演習の土台になります。

## 指示をコミットしてブランチをプッシュする

指示ファイルはリポジトリ内のほかのアセットと同じなので、ほかの項目と同じソース管理の方法で管理します。では、ブランチをコミットしてリポジトリにプッシュしましょう。

1. <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押して、新しいターミナルウィンドウを開きます。
2. ターミナルで次のコマンドを実行し、指示の更新とヘルパーの変更が存在することを確認します。

   ```bash
   git status
   ```

3. ターミナルで、指示の更新と、Copilot がヘルパーの土台のために変更したすべてのファイルをステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # If git status shows additional supporting updates (for example tests), add those files too.
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. ターミナルで、ブランチをリポジトリにプッシュします。

   ```bash
   git push -u origin custom-instructions
   ```

## プルリクエストを作成してマージする

ブランチをプッシュしたので、プルリクエストを作成し、バックログにあるドキュメント標準の Issue と関連付けます。手動でも行えますが、プロジェクトにすでに接続されている GitHub ツールを使って、Copilot に代行させることもできます。Copilot に Issue を探させ、その Issue をクローズする PR を作成させて、マージまで行いましょう。

> [!NOTE]
> これは、Copilot があなたに代わって GitHub 上で操作する最初の演習です。プロジェクトテンプレートによって GitHub のツールがすでにワークスペースに接続されているため、設定は不要です。Copilot が初めてツールを使うときに、VS Code が GitHub へのサインインを求める場合があります。その場合は、プロンプトに従って許可してください。この接続の仕組み (Model Context Protocol) は、後の演習で学びます。

1. codespace 内で Copilot Chat を開きます。
2. <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) を押して Copilot Chat ビューを開き、エージェントピッカーで **Agent** が選択されていることを確認します。
3. 指示ファイルの更新に関連する Issue を探し、指示の更新と新しい publishers ヘルパーの土台の両方を説明する PR を現在のブランチから作成するよう、Copilot に依頼します。

   ```
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot が Issue を探して PR を作成する作業を開始します。
5. Copilot があなたに代わって GitHub の操作を実行することを **Allow** するよう求められたら、コマンドを確認し、問題がなければ **Allow** を選択します。
6. PR が作成されたら、次のプロンプトを使って、PR をマージしてブランチを main に戻すよう Copilot に依頼します。

   ```
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. Copilot があなたに代わって GitHub の操作とシェルコマンドの実行を行うことを **Allow** するよう求められたら、コマンドを確認し、問題がなければ **Allow** を選択します。

これで、GitHub Copilot の助けを借りてプルリクエストを作成し、マージできました。

## まとめと次のステップ

このプロジェクトの指示ファイルから Copilot がどのようにコンテキストを取得するかを確認し、VS Code の Copilot Chat を使って次のことに取り組みました。

- コード生成のプロンプトを送信し、*既存の*指示で Copilot が何を生成するかを確認しました。
- `.github/copilot-instructions.md` にリポジトリ全体の新しい標準を追加しました。
- 同じプロンプトを再実行し、提案されたコードが新しい標準に従う様子を確認しました。
- 次の演習で利用できるように、指示の更新とヘルパーの土台を `main` にコミットしました。

次は、これらの指示を[エージェントモード][next-lesson]で活用し、Copilot がコードベース全体に新機能を追加する様子を確認します。

## リソース

- [GitHub Copilot のカスタマイズのための指示ファイル][instruction-files]
- [カスタム指示を作成するためのベストプラクティス][instructions-best-practices]
- [Copilot のカスタム指示をより良く書くための 5 つのヒント][copilot-instructions-five-tips]
- [GitHub Copilot の個人用カスタム指示][personal-instructions]
- [Awesome Copilot — 指示ファイルなどのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
