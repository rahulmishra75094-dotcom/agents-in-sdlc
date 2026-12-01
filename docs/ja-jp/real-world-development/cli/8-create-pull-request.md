---
title: "レッスン 8 - 機能 PR を作成してマージする"
description: "フィルター機能、インストラクション、スキルの更新、QA プロファイル、テストをまとめてレビューし、PR を作成して Agent Merge を使います。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

フィルター機能の実装、インストラクションの更新、スキルの更新、品質保証（QA）プロファイル、テストはすべて 1 つのブランチに保存されています。まとめてレビューし、プルリクエストを作成しましょう。星評価のプルリクエスト（PR）は手動でマージしましたが、今回は **Agent Merge** にマージ プロセスを任せます。

> [!NOTE]
> 通常は機能、インストラクションの更新、スキルの更新、QA エージェントをいくつかの PR に分けます。このワークショップでは手順を簡潔にするため、フィルター機能と品質管理の作業を 1 つの会話とブランチにまとめ、1 つの PR に含めました。

このレッスンでは、次の内容を学びます。

- Agent Merge とは何か、マージ ライフサイクルをどう自動化するかを確認します。
- 機能全体の変更と検証結果を調べます。
- フィルター機能の PR を作成します。
- レビューの後に限って Agent Merge を有効にし、PR がマージされたことを確認します。

## シナリオ

フィルター機能の作業を通して、Copilot で機能の計画、実装、検証を行いました。Tailspin Toys は、マージの許可を開発者が管理しながら、残りの PR 作業を自動化したいと考えています。

## Agent Merge について

**Agent Merge** は、プルリクエストをマージするために必要な残りの作業を自動化します。有効にすると、Copilot は PR をブロックしている問題（失敗した継続的インテグレーション（CI）チェック、レビュー コメント、必要なリベースなど）に対応し、リポジトリで許可されている場合は GitHub の自動マージを有効にします。

これまでは、ユーザーが **Merge pull request** を選択していました。Agent Merge にその作業を任せることもできます。Agent Merge を有効にする前に、作業をレビューし、マージ可能な状態であることを確認してください。

## Agent Merge で PR を管理する

コードの作成が完了したので、まとめてレビューし、PR を作成して、残りのプロセスを Agent Merge に任せましょう。

1. Codespace に戻ります。
2. `/agent` を入力してエージェント ダイアログを開きます。
3. 一覧から **Default** を選び、<kbd>Enter</kbd> を押します。
4. `/pr create` コマンドで新しい PR を作成します。
5. `/pr agentmerge` を使って Agent Merge を有効にします。
6. Copilot が PR の継続的インテグレーションを監視します。すべてのチェックが成功すると、マージが実行されます。
7. Copilot が「PR #14 was squash-merged successfully.」などのメッセージを表示したことを確認します。

> [!IMPORTANT]
> Agent Merge は、必須の承認、ブランチ保護、マージ キュー、リポジトリ設定、不足しているアクセス許可を回避しません。ブロックされた場合は報告された理由を確認し、リポジトリが許可する場合はレビュー済みの変更を手動でマージしてください。

## まとめと次のステップ

コードの生成、テストと検証、プルリクエストのプロセスなど、開発プロセスのいくつかの部分を自動化しました。このレッスンでは、次の内容を行いました。

- Agent Merge とは何か、マージ ライフサイクルをどう自動化するかを学びました。
- 機能全体の変更と検証結果を調べました。
- フィルター機能の PR を作成しました。
- レビュー後に Agent Merge を有効にし、PR がマージされたことを確認しました。

次は、コンテキスト、モデル、共有、省略可能なクラウドへの委任などに役立つ [Copilot CLI のスラッシュ コマンド][next-lesson]を確認します。

## リソース

- [Copilot CLI でプルリクエストを管理する][manage-prs]
- [Copilot CLI コマンド リファレンス][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
