---
title: "演習 4 - エージェントを監視・管理する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前の2つの演習では、ユーザーエクスペリエンスを改善し機能を追加する、3つのタスクを Copilot cloud agent に依頼しました。cloud agent は非同期かつ自律的に作業しますが、タスクを監視することも重要です。

cloud agent に割り当てたタスクを管理する方法はいくつかあります。たとえば、GitHub.com の[エージェントページ][agents-page]では、オープンなプルリクエスト (PR) があるすべてのエージェントタスクを確認できます。エージェントが行った操作を調べたり、進行中のセッションに追加の指示を出したりできます。

このレッスンでは、次の作業を行います。

- エージェントページで cloud agent のタスクを監視します。
- 進行中のセッションに追加の機能を依頼します。

## シナリオ

エージェントにハイコントラストモードを作成するよう依頼した後、チームはライトモードも追加する良い機会だと考えました。サイトのスタイルと切り替え機能をすでに更新しているため、一緒に実装するのが合理的です。ハイコントラストに加えてライトモードも追加するよう、エージェントの作業に追加の指示を出します。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたタスクの現在の状況を確認します。

1. [Copilot agents ページ](https://github.com/copilot/agents)を開きます。
2. メインペインと左ペインの両方に表示されるタスクの一覧を確認します。次のようなタスクが表示されます。
    - コードベースのドキュメントを更新する。
    - ゲームを変更するための API を生成する。
    - Web サイトにハイコントラストモードを追加する。
3. 実行中のタスクを選択し、Copilot が実行した作業を確認します。次のような操作が含まれます。
    - リポジトリをチェックアウトする。
    - Copilot の作業環境を作成する。
    - MCP サーバーを設定する。
    - 割り当てられたタスクを完了するための各種手順を実行する。

> [!NOTE]
> 表示される手順は、Copilot の作業状況や採用した方法によって異なります。

4. 右側に表示されるプルリクエスト (PR) ペインも確認します。PR と変更されたファイルを確認し、作業状況を監視できます。

## cloud agent の作業に指示を追加する

実行中のタスクを確認できたので、ハイコントラストモードの作業中にライトモードの切り替えも追加するよう Copilot に依頼します。

1. ハイコントラストモードの追加に関するセッションを選択します。正確なタイトルは Copilot が使用した名前や作業状況によって異なります。

    ![mission control の Accessibility セッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了し、作業が始まったことを示すメッセージが表示されるまで、数分間セッションを確認します。
3. **Steer active session while Copilot is working** ダイアログに次のプロンプトを入力します。

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![Copilot が作業中の cloud agent タスクで、セッションへの追加指示ダイアログが強調表示された画面](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot がプロンプトを受け取り、作業計画に反映することを確認します。

## Copilot に作業を続けてもらう

前と同じように、Copilot は更新されたタスクに取り組みます。プロンプトを送信したときに実行中だった手順を完了した後、新しい依頼を作業に取り込みます。

今回も完了まで数分かかります。その間、これまでに学習した内容を振り返りましょう。

## まとめと次のステップ

GitHub Copilot cloud agent のタスクを監視し、ガイドする中心的な場所である Copilot agents ページについて学びました。この mission control では、実行中および完了したすべてのタスクを追跡し、作業をレビューし、進行中のタスクの方向を変更できます。

このレッスンでは、次の作業を行いました。

- mission control とエージェントページで cloud agent のタスクを監視しました。
- 進行中のセッションに機能追加を依頼しました。

Copilot がアクセシビリティ機能を実装している間、次は Copilot が作成したプルリクエストを[反復して改善します][next-lesson]。

## リソース

- [Copilot agents ページ][agents-page]
- [カスタムエージェントについて][custom-agents]

---

| [← 前のレッスン: カスタムエージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復して改善する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
