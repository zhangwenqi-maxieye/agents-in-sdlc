---
title: "レッスン 4 - カスタム instruction で Copilot をガイドする"
description: "リポジトリの instruction を確認し、ドキュメント標準を追加して、フィルタリングのコードに適用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

生成 AI を使うときは、コンテキストが重要です。タスクを特定の方法で行う必要がある場合は、そのガイダンスを Copilot が利用できるようにしておきます。[instruction ファイル][instruction-files]には、どのようなコードが必要かだけでなく、どのように構成すべきかも記述できます。フィルタリングを構築したので、Copilot が使った instruction を確認し、ドキュメント標準を追加して、自分のコードに適用します。

このレッスンでは、次の内容を学習します。

- リポジトリの instruction と、パスを限定した instruction ファイルが、どのようにエージェントに届くかを確認する。
- instruction ファイルを更新して、コーディング標準が守られるようにする。
- instruction ファイルがコードに与える影響を確認する。

## シナリオ

優れた開発チームの多くと同様に、Tailspin Toys にも開発手法に関するガイドラインと要件があります。たとえば、次のようなものです。

- コメントは、コードを言い換えるのではなく、意図や自明でない判断を説明する。
- `db/` と `src/lib/` のエクスポートされた関数では、目的、パラメーター、戻り値を TSDoc/JSDoc で記述する。`db` 引数を注入できる場合は、それも含める。
- 再利用可能な Astro コンポーネントでは `Props` の規約を記述し、関連するコードを変更したときはコメントも最新の状態に保つ。
- 既存のフォーマットと lint のガイダンスは維持する。

instruction ファイルを使うことで、Copilot がこれらの手法に沿ってタスクを実行するための適切な情報を確実に持てるようにします。

## instruction ファイル

カスタム instruction を使うと、Copilot にコンテキストや好みを伝えられるため、コーディング スタイルや要件をより的確に理解してもらえます。これは強力な機能で、より適切な提案やコード スニペットを得るのに役立ちます。好みのコーディング規約、ライブラリ、コードに含めたいコメントの種類まで指定できます。instruction は、リポジトリ全体向けにも、タスク単位のコンテキストを与えるための特定の種類のファイル向けにも作成できます。

instruction ファイルには 2 つの種類があります。

- `.github/copilot-instructions.md`: リポジトリに対する**すべての**リクエストで Copilot に送信される、単一の instruction ファイルです。ほとんどのリクエストに関連する、プロジェクト レベルの情報を記述します。
- `.github/instructions/*.instructions.md`: 特定の言語、ファイルの種類、タスクに対するガイドラインを提供するファイルです。

> [!NOTE]
> ほかの instruction 形式と、そのサポート状況は、環境によって異なります。特定の形式に頼る前に、[カスタム instruction のサポート リファレンス][custom-instructions-support]を確認してください。

## このプロジェクトのカスタム instruction ファイルを確認する

スターター プロジェクトには、最初から一連の instruction ファイルが含まれています。変更を加える前に、すでにあるものを確認して、その影響を見てみましょう。

1. Codespace に戻ります。
2. Codespaces のエディター (ターミナルではなく) で、`.github/copilot-instructions.md` を開きます。
3. ファイルを確認し、プロジェクトの簡単な説明とコーディングのガイダンスに注目します。これらの instruction は、このリポジトリでの Copilot とのすべてのやり取りに適用されます。
4. `.github/instructions` フォルダーを開き、ファイルを確認します。Astro ファイル、Drizzle データ レイヤー、テストなどに対する instruction があることに注目します。
5. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドに注目してください。これは、どのファイルに instruction を適用するかを決める glob を設定します。
6. `.github/instructions/drizzle.instructions.md` を開き、ほかの instruction ファイルや既存のプロジェクト ファイルへのリンクに注目します。これにより、大きな instruction のセットを再利用しやすい小さなファイルに分割でき、従うべき例も Copilot に示せます。

## チームのガイダンスに合わせて instruction ファイルを更新する

用意されているファイルは出発点としては良いものですが、まだ不足があります。中心となる `copilot-instructions.md` ファイルを変更して、新しく生成される TypeScript に TSDoc コメントが追加されるようにします。

1. `.github/copilot-instructions.md` で、**Code formatting guidance** というセクションを探します。35 行目付近にあります。
2. 次の内容を、最後の箇条書きとして追加します。

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

ファイルは自動的に保存されます。

## 更新したガイダンスを使う

Copilot CLI は、会話の開始時にリポジトリの instruction を読み込みます。更新した instruction を保存したら、フィルタリングの会話をいったん終了して再開します。そうすることで、機能に関するコンテキストを失わずに、Copilot が新しいガイダンスから作業を始められます。

1. フィルタリングの会話がまだ開いている場合は、`/exit` を入力して閉じます。Copilot CLI は会話を自動的に保存します。
2. `game-filters-cli` ブランチのリポジトリ ルートから、保存した会話を再開します。

   ```bash
   copilot --resume
   ```

   プロンプトが表示された場合は、フィルタリングの会話を選択し、`game-filters-cli` ブランチがチェックアウトされていることを確認します。
3. Copilot に、更新したガイダンスの適用を依頼します。

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. `/diff` を入力し、変更された TypeScript ファイルを読みます。新しく生成された TSDoc コメントに注目し、コードを正確に説明していることを確認します。

## まとめと次のステップ

Copilot CLI が instruction ファイルからどのようにコンテキストを取得するかを確認し、新しい標準を機能に適用しました。具体的には、次のことを行いました。

- リポジトリの instruction と、パスを限定した instruction ファイルが、どのようにエージェントに届くかを確認した。
- instruction ファイルを更新して、コーディング標準が守られるようにした。
- instruction ファイルがコードに与える影響を確認した。

次は、[再利用できる quality-checks スキルをカスタマイズして実行し][next-lesson]、lint とテストが一貫して実行されるようにします。

## リソース

- [Copilot CLI にカスタム instruction を追加する][instruction-files]
- [カスタム instruction のサポート][custom-instructions-support]
- [カスタム instruction を作成するためのベスト プラクティス][instructions-best-practices]
- [Awesome Copilot — instruction ファイルなどのリソース集][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
