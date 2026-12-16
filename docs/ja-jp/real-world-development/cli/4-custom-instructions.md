---
title: "レッスン 4 - カスタム指示で Copilot をガイドする"
description: "リポジトリの指示を確認し、ドキュメント作成の標準を追加して、フィルター機能のコードに適用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

生成 AI を使うときは、コンテキストが重要です。特定の方法でタスクを実行したい場合は、そのガイダンスを Copilot が参照できるようにします。[指示ファイル][instruction-files]には、作成するコードだけでなく、その構成方法も記述できます。フィルター機能を構築したので、Copilot が参照した指示を確認し、ドキュメント作成の標準を追加して、コードに適用しましょう。

このレッスンでは、次の作業を行います。

- リポジトリの指示ファイルと、パスを指定した指示ファイルがエージェントに適用される仕組みを確認します。
- コーディング標準に従うよう、指示ファイルを更新します。
- 指示ファイルがコードに与える影響を確認します。

## シナリオ

Tailspin Toys には、開発手法に関するガイドラインと要件があります。たとえば、次のようなものです。

- コメントには、コードの繰り返しではなく、意図や自明でない判断を記述する。
- `db/` と `src/lib/` のエクスポートされた関数では、目的、パラメーター、戻り値、および存在する場合は注入可能な `db` 引数を TSDoc/JSDoc で文書化する。
- 再利用可能な Astro コンポーネントでは `Props` の仕様を文書化し、関連するコードの変更に合わせてコメントを更新する。
- 既存のフォーマットと lint のガイダンスを維持する。

指示ファイルを使い、これらの開発プラクティスに沿って Copilot が作業できるようにします。

## 指示ファイル

カスタム指示を使うと、コーディングスタイルや要件を Copilot に伝えられます。これは、関連性の高い提案やコードスニペットを生成するようにガイドできる便利な機能です。使用するコーディング規約、ライブラリ、追加したいコメントの種類などを指定できます。リポジトリ全体、または特定の種類のファイルに対する指示を作成できます。

指示ファイルには、次の2種類があります。

- `.github/copilot-instructions.md` は、リポジトリへの**すべての**リクエストで Copilot に送信される単一の指示ファイルです。Copilot に送るほとんどのチャットや CLI リクエストに関係する、プロジェクト全体の情報を記載します。
- `.github/instructions/*.instructions.md` は、特定の言語、ファイルの種類、タスクに対するガイドラインを記載します。

> [!NOTE]
> 環境によって、ほかの指示形式への対応状況は異なります。特定の形式に依存する前に、[カスタム指示のサポートに関するリファレンス][custom-instructions-support]を確認してください。

## プロジェクトのカスタム指示ファイルを確認する

スターター プロジェクトには、すでにいくつかの指示ファイルがあります。変更を加える前に、内容を確認して、指示による影響を調べましょう。

1. Codespace に戻ります。
2. Codespaces エディターで (ターミナルではなく) `.github/copilot-instructions.md` を開きます。
3. プロジェクトの簡単な説明とコーディングに関するガイダンスを確認します。この指示は、このリポジトリの Copilot とのすべてのやりとりに適用されます。
4. `.github/instructions` フォルダーを開き、ファイルを確認します。Astro ファイル、Drizzle データ層、テストなどに関する指示があります。
5. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フロントマターは、どのファイルに指示を適用するかを決める glob です。
6. `.github/instructions/drizzle.instructions.md` を開き、ほかの指示ファイルや既存のプロジェクトファイルへのリンクを確認します。これにより、大きな指示を再利用可能な小さなファイルに分け、コード生成の参考例を指定できます。

## チームのガイダンスに合わせて指示ファイルを更新する

既存のファイルは有用ですが、まだ不足があります。中核となる `copilot-instructions.md` に、生成された TypeScript に TSDoc コメントを追加する標準を記述します。

1. `.github/copilot-instructions.md` で、**Code formatting guidance** というセクションを探します。35行目付近にあります。
2. 次の Markdown を、そのセクションの最後に追加します。

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

ファイルは自動的に保存されます。

## 更新したガイダンスを適用する

Copilot CLI は会話の開始時にリポジトリの指示を読み込みます。フィルター機能のコンテキストを保ったまま、新しい指示を読み込むために会話を終了して再開します。

1. フィルター機能の会話が開いている場合は、`/exit` を入力して終了します。Copilot CLI は会話を自動的に保存します。
2. `game-filters-cli` ブランチで、リポジトリのルートから保存した会話を再開します。

   ```bash
   copilot --resume
   ```

   メッセージが表示された場合は、フィルター機能の会話を選び、`game-filters-cli` ブランチがチェックアウトされていることを確認します。
3. 次のプロンプトで、更新したガイダンスを適用するよう Copilot に依頼します。

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. `/diff` を入力し、変更された TypeScript ファイルを確認します。新しい TSDoc コメントが追加され、コードを正確に説明していることを確認します。

## まとめと次のステップ

指示ファイルを使って Copilot がコンテキストを取得する仕組みを確認し、新しい標準を機能に適用しました。このレッスンでは、次の作業を行いました。

- リポジトリの指示ファイルと、パスを指定した指示ファイルがエージェントに適用される仕組みを確認しました。
- コーディング標準に従うよう、指示ファイルを更新しました。
- 指示ファイルがコードに与える影響を確認しました。

次は、再利用可能な `quality-checks` スキルを[カスタマイズして実行し][next-lesson]、lint とテストを一貫して実行できるようにします。

## リソース

- [Copilot CLI のカスタム指示を追加する][instruction-files]
- [カスタム指示のサポート][custom-instructions-support]
- [カスタム指示を作成するためのベストプラクティス][instructions-best-practices]
- [Copilot 向けのより良いカスタム指示を書くための5つのヒント][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
