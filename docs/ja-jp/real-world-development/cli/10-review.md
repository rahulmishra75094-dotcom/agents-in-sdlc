---
title: "レッスン 10 - まとめと次のステップ"
description: "Copilot CLI のワークフロー、2 つのプルリクエスト、再利用可能なカスタマイズ、追加リソースを振り返ります。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

GitHub Copilot CLI を使い、Tailspin Toys の一連の開発ワークフローを進めました。次の内容を行いました。

- Codespace を準備し、Copilot CLI をインストールし、プロジェクトを確認して、登録済みのフィルター機能の Issue を見つけました。
- 星評価を追加し、転送されたブラウザーで結果を確認して、最初のプルリクエスト（PR）を手動でマージしました。
- フィルター機能の Issue から作業を始め、Plan モードで方針を定め、Autopilot モードで作成し、Interactive モードでレビューしました。
- カスタム インストラクションでエージェントを導き、既存の `quality-checks` スキルをカスタマイズして、ユニットテスト、lint、型チェックを実行しました。
- Playwright Model Context Protocol（MCP）サーバーを追加し、実際のブラウザーでフィルターを確認しました。
- 品質保証（QA）カスタムエージェントを作成して選択し、要件、テスト カバレッジ、スキルの結果、ブラウザーでの根拠を確認しました。
- フィルター機能全体の変更をレビューし、フィルター機能の PR に対して Agent Merge を許可しました。
- コンテキスト、モデル、共有、省略可能なクラウドへの委任に使うスラッシュ コマンドを確認しました。

## リリースした内容

このワークショップには、それぞれ更新済みの `main` から作成した個別のブランチで進める、2 つの PR の節目があります。

1. **星評価:** 既存の `starRating` と未評価の状態を示すメッセージをゲーム カードに表示します。
2. **フィルターと品質ワークフロー:** フィルター機能を実装し、インストラクションを更新して機能に適用し、`quality-checks` のレポートをカスタマイズして QA プロファイルを作成し、関連するテストを追加します。

フィルター機能の計画から PR の作成まで、同じ会話とブランチを使いました。ワークショップの手順を簡潔にするため、作業を 1 つの PR にまとめています。

## さまざまな検証方法

自動テスト、自分で行うブラウザー確認、MCP を通じた Copilot のブラウザー操作でコードを確認しました。`quality-checks` スキルは、ユニットテスト、lint、型チェックを実行し、新しい形式で報告しました。QA は要件とテスト カバレッジのレビューにその結果を加え、PR の前にまとめて確認しました。

追加するテストは、実際に不足しているカバレッジを補うものである必要があります。新しいテストが不要と判断する QA の実行も、適切な場合があります。マージを許可する前に、コードと根拠をレビューしてください。変更を加えたら、影響を受ける検証結果を更新します。

## ベスト プラクティス

Copilot に与えるコンテキストやツールが、作業内容に影響します。このワークショップでは、インストラクションの更新、スキルのカスタマイズ、QA プロファイルの作成、MCP サーバーの設定を行いました。会話をまたいでこれらのカスタマイズを再利用し、チームのニーズに合わせて調整してください。インストラクションは標準を定め、スキルは繰り返し可能なタスクを説明し、カスタムエージェントは専門的な役割を定義し、MCP サーバーは外部ツールに接続します。エージェントの要約だけでなく、実際の変更とツールの結果を確認してください。

タスクに合わせて**モードとモデル**を選びます。作成前に方針を検討するには **Plan**、範囲を絞った変更に関与し続けるには **Interactive**、範囲の明確なタスクには **Autopilot** を使います。定型的な編集には高速なモデルを、複雑な作業にはより高性能なモデルを選びます。

インフラストラクチャと同じく、コンテキストも重要です。何を、なぜ、どのように作成するかを明確に説明すると、結果が大きく変わります。

## さらに試す

主なワークフローは完了しました。Copilot CLI には、試してみる価値のある機能がほかにもあります。

- `/review` でコードレビュー エージェントに変更を分析してもらいます。
- `/rubber-duck` で問題を相談し、別の視点を得ます。
- `/fleet` で独立したサブタスクを並行して調整します。
- `/worktree` で別のタスクを分離します。
- `/delegate` でタスクを Copilot cloud agent に送信します。

## 次のステップ

どのツールでも、上達する一番の方法は使い続けることです。本番コード、趣味のコード、何年も作りたいと思っていた小さなアプリなどで活用してください。チームで学んだことを共有し、互いの経験から学びましょう。ドキュメントも引き続き確認してください。

ターミナルから Tailspin Toys を拡張する場合は、省略可能な [Foundry Backer Concierge シリーズ][foundry]に進みます。ほかの環境と比較するには、[VS Code ワークショップ][vscode]、[GitHub Copilot app ワークショップ][app]、または [Copilot cloud agent ワークショップ][cloud]をご覧ください。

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
