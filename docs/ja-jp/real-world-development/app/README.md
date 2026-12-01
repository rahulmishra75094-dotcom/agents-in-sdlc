---
slug: ja-jp/real-world-development/app
title: "GitHub Copilot app"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

**[GitHub Copilot app](https://docs.github.com/copilot/concepts/agents/github-copilot-app)** は Copilot CLI を基盤とするデスクトップ アプリで、エージェント主導の開発を集中的に行う単一のワークスペースにまとめます。並列エージェント セッション、切り替え可能なセッション モード、共有 Canvas、GitHub Issue とプルリクエストのネイティブな管理機能を利用できます。さらに **Agent Merge** は、リベース、レビュー フィードバック、継続的インテグレーション（CI）の修正、マージを通じてプルリクエストを進めます。

このワークショップでは、Tailspin Toys の一連の開発ワークフローに沿って作業します。

1. プロジェクトを準備し、アプリをインストールしてリポジトリを接続し、ワークスペースと用意されたバックログを確認します。
2. 星評価の小さな変更を加え、ブラウザーでレビューして、最初のプルリクエスト（PR）を手動でマージします。
3. フィルター機能の Issue から始め、**Plan** モードで方針を定め、**Autopilot** モードで作成し、**Interactive** モードでレビューします。
4. リポジトリのインストラクションを更新し、フィルター機能の作業に適用します。
5. 既存の `quality-checks` スキルをカスタマイズし、プロジェクトのチェックを実行します。
6. Playwright Model Context Protocol（MCP）サーバーを追加し、ブラウザーでフィルター機能を確認します。
7. 品質保証（QA）カスタムエージェントを作成して使い、要件、テスト カバレッジ、検証の根拠をレビューします。
8. フィルター機能全体の変更をレビューし、2 つ目の PR に Agent Merge を使います。
9. Canvas が利用できることを確認し、Database Explorer を使い、リポジトリに保存するトリアージ Canvas を作成してテストします。必要な機能を利用できない場合は、ブロッカーを記録して読み取り専用の代替手段を使うか、まとめに進みます。

ワークショップの焦点を絞るため、PR は 2 つ作成します。1 つ目は星評価、2 つ目はインストラクションとスキルの更新、QA プロファイル、テストを含むフィルター機能です。どちらも更新済みの `main` から開始します。フィルター機能と品質管理の作業では 1 つのセッション、worktree、ブランチを共有し、各ツールの使い方を学びながら作業を活用します。最後の Canvas 演習も同じセッションで行い、PR ワークフローを繰り返さずに、共有サーフェスの作成とテストに集中します。

## レッスン

| レッスン | トピック | 説明 |
|--------|-------|-------------|
| [0. 前提条件][ex0] | セットアップ | Node.js をインストールし、Tailspin Toys プロジェクトの自分用コピーを作成します |
| [1. Copilot app をインストールする][ex1] | セットアップ | アプリをインストールしてプロジェクトを接続し、ワークスペースを確認します |
| [2. 星評価を追加する: 手軽な改善][ex2] | 最初の変更 | 既存の評価と未評価時の表示を追加し、PR 1 をマージします |
| [3. エージェント モード: Plan と Autopilot][ex3] | エージェント モード | Issue から機能を計画し、Autopilot で作成し、Interactive モードでレビューします |
| [4. カスタム インストラクションで Copilot を導く][ex4] | コンテキスト | インストラクションを確認して更新し、フィルター機能に適用します |
| [5. quality-checks スキルをカスタマイズして使う][ex5] | 反復可能なチェック | 既存のスキルを確認し、レポート形式を変更して実行します |
| [6. Playwright MCP で機能を検証する][ex6] | ブラウザーによる確認 | Customize から MCP を設定し、フィルターの動作を確認します |
| [7. QA エージェントを作成して使う][ex7] | 要件とカバレッジ | 専門的なプロファイルを作成して選び、最終的な検証根拠を集めます |
| [8. 機能 PR を作成してマージする][ex8] | レビューとマージ | フィルター機能、インストラクション、スキル、QA プロファイル、テストをレビューし、2 つ目の PR に Agent Merge を使います |
| [9. Canvas を確認して作成する][ex9] | コラボレーション | Database Explorer を使い、リポジトリに保存するトリアージ Canvas を作成してテストします |
| [10. まとめと次のステップ][ex10] | まとめ | ワークフロー、成果物、追加のリソースを振り返ります |

## 前提条件

このワークショップに参加する前に、次のものを用意してください。

- [ ] 有効な **Copilot Student、Pro、Pro+、Business、Enterprise** プランの GitHub アカウント
- [ ] **macOS、Linux、Windows** のいずれかを実行するコンピューター
- [ ] コンピューターに[インストールされた Git][install-git]

> [!TIP]
> 有料プランをお持ちでない場合、認定を受けた学生は [GitHub Education][callout-student-plan-education] を通じて GitHub Copilot を無料で利用できます。**Copilot Student** プランには、このワークショップで使うエージェント、MCP、コードレビュー、Copilot CLI の機能が含まれているため、すべてのハーネスを完了できます。

> [!NOTE]
> Copilot app は Codespace ではなく自分のコンピューターで動作します。[前提条件のレッスン][ex0]では、アプリをインストールする前に Node.js をインストールし、プロジェクトのコピーを作成します。

> [!NOTE]
> Copilot Business または Copilot Enterprise を使う場合、管理者が **GitHub Copilot app** ポリシーを有効にしておく必要があります。これは Copilot CLI のポリシーとは別の設定です。

## はじめに

**[前提条件から始める →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-install-copilot-app/
[ex2]: 2-add-star-rating/
[ex3]: 3-agent-modes/
[ex4]: 4-custom-instructions/
[ex5]: 5-agent-skills/
[ex6]: 6-mcp-playwright/
[ex7]: 7-qa-agent/
[ex8]: 8-create-pull-request/
[ex9]: 9-canvases/
[ex10]: 10-review/
[install-git]: https://github.com/git-guides/install-git
[callout-student-plan-education]: https://github.com/education/students
