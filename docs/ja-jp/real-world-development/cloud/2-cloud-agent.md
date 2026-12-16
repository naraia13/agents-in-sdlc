---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム指示][previous-lesson] |
|:--|

技術的負債に悩んでいない組織は、ほとんどないでしょう。未解決のセキュリティ問題、更新が必要なレガシーコード、実装の時間がなくバックログに残った機能リクエストなど、さまざまな問題があります。GitHub Copilot の cloud agent は、コードの更新や機能の追加などのタスクを自律的に実行できます。作業が終わると、人間の開発者がレビューできるドラフト PR を作成します。手間のかかるタスクを任せることで、開発者はより大きな課題に集中できます。

Copilot cloud agent を使って、次の内容を確認します。

- コードを生成する環境のカスタマイズ。
- 操作を安全に行う方法。
- Issue の範囲を明確にする重要性。
- Issue を Copilot に割り当てる方法。

## シナリオ

Tailspin Toys には解消したい技術的負債があります。最初のサイトを開発した委託先がドキュメントを残さなかったため、アプリケーションにはほとんどドキュメントがありません。まず、アプリケーションのエクスポートされたすべての関数に TSDoc のドキュメントコメントを追加します。

また、デザインチームはゲームを見つけやすくしたいと考えています。各ゲームの詳細ページに、同じカテゴリーに属する他のゲームを表示し、閲覧を続けられるようにします。現時点では、受け入れテストで UX を試せる程度の実装があれば十分です。この作業はブロックされていますが、今は優先度の高い Issue がほかにあります。

どちらも、優先度が下がりやすいタスクの例です。Copilot cloud agent に割り当てると、開発者がほかの作業に集中している間、非同期に処理してもらい、後から結果をレビューできます。

## GitHub Copilot cloud agent について

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) は、人間の開発者と同じように、バックグラウンドでタスクを実行できます。人間と一緒に作業する場合と同様に、[GitHub Issue を Copilot に割り当てる][assign-issue]など、いくつかの方法で作業を依頼できます。割り当てると、Copilot は進行状況を追跡するドラフトのプルリクエストを作成し、環境を準備してタスクに取りかかります。作業中でも完了後でも、Copilot のセッションを確認できます。提案された解決策のレビュー準備ができると、プルリクエストで通知されます。

## 範囲を明確にした指示の重要性

GitHub Copilot に魔法はありません。考える作業を省けるわけではありません。一見簡単な操作でも、詳しく調べると複雑さが分かります。[Copilot cloud agent に依頼するタスクの範囲を慎重に決めてください][cloud-agent-best-practices]。AI ペアプログラマーとして、段階的に進め、学び、試し、適応させます。生成 AI を導入しても、ソフトウェア開発の基本は変わりません。

## このリポジトリのカスタム指示

前の演習では、カスタム指示が Copilot をガイドする仕組みを確認しました。カスタム指示の演習をすでに完了していれば、`.github/copilot-instructions.md` が機能することを確認済みです。まだの場合は、今ここで確認しておきましょう。Copilot cloud agent に作業を依頼する前に、このリポジトリに含まれる指示ファイルを参照し、後ほどその影響を確認します。

リポジトリの GitHub Web UI で次のファイルを開きます。codespace を起動済みの場合は、codespace から開いてもかまいません。

- `.github/copilot-instructions.md` — **Code standards** セクション、特に TypeScript の規約と TSDoc のドキュメントコメントに関する要件を確認します。
- `.github/instructions/unit-tests.instructions.md` — `applyTo` フロントマターに注目してください。`**/*.test.ts` に一致するファイルに指示が適用されます。

次のセクションで `Code lacks documentation` Issue を cloud agent に割り当てると、これらの指示に基づく TSDoc コメント、TypeScript の規約、コメントヘッダーが、生成されたプルリクエストに反映されます。後の演習で PR をレビューするときに、改めて確認します。

## Copilot cloud agent の開発環境を設定する

誰がコードを書く場合でも、多くの場合は専用の環境やセットアップスクリプトが必要です。タスクを Copilot に割り当てる場合も同様です。Copilot はソフトウェアエンジニアのように作業します。

Cloud agent は [GitHub Actions][github-actions] を使って作業環境を構築します。作業を始める前に実行する[セットアップワークフロー][setup-workflow]を `.github/workflows/copilot-setup-steps.yml` に作成して、環境をカスタマイズできます。これにより、必要な開発ツールや依存関係を使用できるようになります。このワークショップでは、学習を進めやすいよう、事前に設定されています。単一の Astro アプリのために、Node.js、プロジェクトの依存関係、エンドツーエンドテスト用のブラウザーバイナリ、マイグレーションとシードが済んだ SQLite データベースを利用できます。

```yaml
name: "Copilot Setup Steps"

# リポジトリの "Actions" タブからセットアップ手順をテストできます。
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 自分の手順に必要な最小限の権限を設定します。Copilot は自身の操作用トークンを受け取ります。
    permissions:
      # セットアップ手順でリポジトリを複製して依存関係をインストールする場合などは、`contents: read` 権限が必要です。セットアップ手順で複製しない場合、手順の完了後に Copilot が自動的に複製します。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # フロントエンド / アプリのセットアップ — Node.js (アプリ全体は Astro + Drizzle/libSQL)
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # ローカルの SQLite データベースをマイグレーションしてシードし、ビルドとテスト用のデータを準備します。
      - name: Set up the database
        run: npm run db:setup
```

ほかの GitHub ワークフローと同じ形式ですが、いくつか重要な点があります。

- `copilot-setup-steps` というジョブが1つあります。このジョブは Copilot がプルリクエストの作業を始める前に、GitHub Actions で実行されます。
- `workflow_dispatch` トリガーに注目してください。リポジトリの **Actions** タブからワークフローを手動実行できます。Copilot の作業開始を待たずに、正常に実行されるかテストするのに便利です。

## ドキュメントを追加する

ドキュメントの重要性は広く認識されていますが、多くのプロジェクトでは情報が古いか、ドキュメントが不足しています。こうした技術的負債は放置されやすく、生産性を下げ、コードベースの保守や新しいメンバーの受け入れを難しくします。Copilot はドキュメントの作成に役立つため、cloud agent に依頼するのに適したタスクです。バックグラウンドで必要なドキュメントを生成してもらい、後の演習で結果を確認します。

1. 新しいブラウザータブで github.com のリポジトリを開きます。
2. **Issues** タブを選択します。
3. **New issue** を選択して、新しい Issue のダイアログを開きます。
4. **Blank issue** を選択します。
5. **Title** に `Code lacks documentation` と入力します。
6. **Description** に次の内容を入力します。

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. **Create** を選択して Issue を作成します。
8. 右側にある **Assign to Copilot** を選択し、割り当てダイアログを開きます。

  ![Copilot を Issue に割り当てる画面](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。
10. **Pull Requests** タブを選択します。
11. 新しく作成されたプルリクエスト (PR) を開きます。タイトルは `[WIP]: Code lacks documentation` のようなものです。PR が一覧に表示されない場合は、少し待ってからブラウザーを更新してください。
12. 数分後、Copilot が PR に TODO リストを作成します。

> [!NOTE]
> Copilot の TODO リストが PR に表示されるまで数分かかることがあります。Copilot は先ほど紹介したワークフローを実行して環境を作り、プロジェクトを分析して、問題に取り組む方法を決めています。

13. リストと、実行するタスクを確認します。
14. プルリクエストのタイムラインを下にスクロールし、Copilot が Issue の作業を開始したことを示す更新を確認します。
15. **View session** ボタンを選択します。

  ![Copilot セッションの表示](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 表示が更新されない場合は、ウィンドウを更新してください。

16. ライブセッションをスクロールしながら、Copilot の作業を確認します。コードを調査して状態を把握し、計画を立て、コードを作成する様子を確認できます。

完了まで数分かかることがあります。Copilot cloud agent の主な利点は、タスクを非同期に実行し、その間ほかの作業に集中できることです。この利点を活かすため、cloud agent に別のタスクを割り当ててから、アプリケーションへの機能追加に取り組みます。

## ゲーム詳細ページに関連ゲームを追加する

GitHub Copilot cloud agent の利点の1つは、作業を分けられることです。デザインチーム向けの関連ゲーム表示に長時間かからないとしても、その時間を別の作業に活用できます。cloud agent にタスクを割り当てましょう。

1. github.com のリポジトリに戻ります。
2. **Issues** タブを選択します。
3. **New issue** を選択して、新しい Issue のダイアログを開きます。
4. **Blank issue** を選択します。
5. **Title** に `Show related games on the game details page` と入力します。
6. **Description** に次の内容を入力します。

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
    ```

7. **Create** を選択して Issue を作成します。
8. 右側にある **Assign to Copilot** を選択し、割り当てダイアログを開きます。

  ![Copilot を Issue に割り当てる画面](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

間もなく、Copilot が作業を始めたことを示す 👀 が Issue の最初のコメントに表示されます。

![Copilot が Issue に取り組んでいることを示す目の絵文字](../../../_images/ex4-issue-eyes-emoji.png)

Copilot は2つ目の依頼に取り組んでいます。Copilot cloud agent はソフトウェアエンジニアのように作業します。常に監視する必要はなく、完了後にレビューできます。次は、カスタムエージェントの作成と使用について確認しましょう。

## まとめと次のステップ

[GitHub Copilot cloud agent][copilot-agents] を使う方法を学びました。cloud agent に Issue を割り当て、非同期に作業してもらえます。技術的負債の解消、新機能の作成、別のフレームワークへのコード移行などに活用できます。

このレッスンでは、次の内容を確認しました。

- コードを生成する環境のカスタマイズ。
- 操作を安全に行う方法。
- Issue の範囲を明確にする重要性。
- Issue を Copilot に割り当てる方法。

cloud agent がバックグラウンドで作業する間、次はカスタムエージェントを作成して使います。[Copilot cloud agent は MCP サーバー][cloud-agent-mcp]とカスタム指示も利用できます。カスタム指示は前の演習で確認しました。

## リソース

- [Copilot cloud agent について][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent のセットアップワークフローのベストプラクティス][cloud-agent-best-practices]

| [次のレッスン: カスタムエージェント →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
