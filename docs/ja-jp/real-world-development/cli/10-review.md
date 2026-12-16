---
title: "レッスン 10 - 振り返りと次のステップ"
description: "Copilot CLI のワークフロー、2つのプルリクエスト、再利用可能なカスタマイズ、追加リソースを振り返ります。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

GitHub Copilot CLI を使い、Tailspin Toys の一連のワークフローに取り組みました。次の作業を行いました。

- Codespace を準備し、Copilot CLI をインストールして、プロジェクトを確認し、登録済みのフィルター機能の Issue を見つけました。
- 星評価を追加し、転送されたブラウザーで結果を確認して、最初のプルリクエスト (PR) を手動でマージしました。
- フィルター機能の Issue から始め、Plan モードで方法を決め、Autopilot モードで構築して、Interactive モードでレビューしました。
- カスタム指示を追加し、既存の `quality-checks` スキルをカスタマイズして、ユニットテスト、lint、型チェックを実行しました。
- Playwright Model Context Protocol (MCP) サーバーを追加し、実際のブラウザーでフィルター機能を確認しました。
- 品質保証 (QA) カスタムエージェントを作成して選択し、要件、カバレッジ、スキルの結果、ブラウザーでの検証証拠を評価しました。
- フィルター機能全体をレビューし、Agent Merge を許可しました。
- コンテキスト、モデル、共有、cloud agent への任意の委任に使うスラッシュコマンドを確認しました。

## リリースした内容

このワークショップには、それぞれ更新済みの `main` から作成した2つの PR があります。

1. **星評価**: 既存の `starRating` と、評価されていない場合の状態をゲームカードに表示します。
2. **フィルター機能と品質ワークフロー**: フィルター機能を実装し、指示を更新してその内容を機能に適用します。`quality-checks` のレポートをカスタマイズし、QA プロファイルを作成して、関連するテストを追加します。

フィルター機能の計画から PR の作成までは、同じ会話とブランチを使用しました。ワークショップを簡潔にするため、これらの作業を1つの PR にまとめています。

## さまざまな検証方法

自動テスト、ブラウザーでの手動確認、MCP 経由の Copilot によるブラウザー操作など、複数の方法でコードを確認しました。`quality-checks` スキルはユニットテスト、lint、型チェックを実行し、変更したレポート形式で結果を出しました。QA はこれらの結果と、要件やテストカバレッジのレビューをまとめて PR の前に確認しました。

テストは、実際の不足を補うものである必要があります。QA の実行で新しいテストが不要と判断される場合もあります。コードと証拠をレビューしてからマージを許可し、変更した場合は関連する検証結果を更新してください。

## ベストプラクティス

Copilot に与えるコンテキストとツールが、作業結果に影響します。このワークショップでは、指示を更新し、スキルをカスタマイズして、QA プロファイルを作成し、MCP サーバーを設定しました。会話をまたいで再利用し、チームのニーズの変化に合わせて調整してください。指示は標準を設定し、スキルは繰り返し実行するタスクをまとめ、カスタムエージェントは専門的な役割を定義し、MCP サーバーは外部ツールに接続します。エージェントの要約だけでなく、実際の変更とツールの結果を確認してください。

タスクに合わせて**モードとモデル**を選びます。構築の前に方法を検討するには **Plan**、範囲を絞った変更に参加し続けるには **Interactive**、範囲が明確なタスクには **Autopilot** を使います。定型的な編集には高速なモデルを、複雑な作業にはより高性能なモデルを選びます。

インフラストラクチャと同じように、コンテキストも重要です。何を、なぜ、どのように構築するのかを明確に伝えると、結果が大きく変わります。

## さらに試す

主要なワークフローを学びました。Copilot CLI の機能をさらに確認するには、次のコマンドを試してください。

- `/review` でコードレビューエージェントに変更を分析してもらいます。
- `/rubber-duck` で問題を相談し、別の視点から検討します。
- `/fleet` で独立したサブタスクを並行して調整します。
- `/worktree` で別のタスクを分離します。
- `/delegate` でタスクを Copilot cloud agent に送ります。

## 次のステップ

どのツールも、使い続けることで上達します。実際のコード、趣味のコード、ずっと作りたかった小さなアプリなどで活用してください。チームで学びを共有し、ほかのメンバーから学びましょう。そして、ドキュメントも引き続き確認してください。

ターミナルから Tailspin Toys をさらに拡張したい場合は、オプションの [Foundry Backer Concierge シリーズ][foundry]に進みます。ほかの環境での作業を比べるには、[VS Code ワークショップ][vscode]、[GitHub Copilot app ワークショップ][app]、または [Copilot cloud agent ワークショップ][cloud]を確認してください。

## リソース

- [GitHub Copilot CLI について][about-cli]
- [Copilot CLI コマンド リファレンス][cli-reference]
- [Copilot CLI をカスタマイズする][customize-cli]
- [Copilot CLI でプルリクエストを管理する][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
