---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム インストラクション][previous-lesson] |
|:--|

技術的負債に悩んでいない組織は、ほとんどないでしょう。未解決のセキュリティ問題、更新が必要なレガシー コード、実装する時間がなくバックログに残った機能リクエストなどがあります。GitHub Copilot の cloud agent は、コードの更新や機能追加などのタスクを自律的に実行できます。エージェントは作業を終えると、人間の開発者がレビューできるドラフト PR を作成します。手間のかかるタスクを任せて開発プロセスを加速し、開発者はより大きな課題に集中できます。

Copilot cloud agent を使って、次の内容を学びます。

- コード生成環境をカスタマイズする
- 操作を安全に行う
- 範囲を明確にした Issue の重要性
- Copilot に Issue を割り当てる

## シナリオ

Tailspin Toys は、いくつかの技術的負債を解決したいと考えています。最初のサイトを開発した委託先が、ドキュメントの整備を十分に行っていませんでした。実際に確認すると、ドキュメントはまったくありません。まず、アプリケーションのエクスポートされたすべての関数に TSDoc のドキュメント コメントを追加します。

また、デザインチームはゲームを見つけやすくしたいと考えています。各ゲームの詳細ページに、同じカテゴリーのほかのゲームを表示し、ユーザーがさらにゲームを探せるようにします。まだ完成度の高い実装は必要なく、UX の受け入れテストに使えるものを求めています。この作業は現在ブロックされていますが、さらに優先度の高い Issue がほかにあります。

どちらも、優先順位が下がりやすいタスクの例です。Copilot cloud agent に割り当てると、エージェントが非同期に作業する間、開発者は別のタスクに集中できます。その後、戻ってきて Copilot の作業が期待どおりか確認できます。

## GitHub Copilot cloud agent について

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) は、人間の開発者と同じようにバックグラウンドでタスクを実行できます。たとえば、[GitHub Issue を Copilot に割り当てる][assign-issue]方法があります。割り当てると、Copilot は進捗を記録するドラフトのプルリクエストを作成し、環境をセットアップしてタスクに取りかかります。実行中または完了後に Copilot のセッションを詳しく確認できます。提案された解決方法をレビューできる状態になると、プルリクエストで通知されます。

## 範囲を明確にした指示の重要性

GitHub Copilot に魔法はありません。考える作業を省略できるわけではありません。一見簡単そうな作業でも、詳しく調べると複雑な場合があります。[Copilot cloud agent に依頼するタスクの範囲を慎重に決めてください][cloud-agent-best-practices]。AI ペア プログラマーとして扱い、段階的に進め、学び、試し、必要に応じて方法を調整します。生成 AI が加わっても、ソフトウェア開発の基本は変わりません。

## このリポジトリのカスタム インストラクション

前の演習では、カスタム インストラクションが Copilot をどう導くかを確認しました。カスタム インストラクションの演習をすでに行った場合は、`.github/copilot-instructions.md` が機能していることを確認済みです。まだの場合は、ここで内容を簡単に見てみましょう。Copilot cloud agent に作業を割り当てる前に、このリポジトリに含まれるインストラクション ファイルを読み取り専用で確認しておくと、後でその効果を見つけやすくなります。

GitHub の Web UI または起動中の Codespace で、次のファイルを開きます。

- `.github/copilot-instructions.md` — **Code standards** セクション、特に TypeScript の規約と TSDoc のドキュメント コメントに関する要件を確認します。
- `.github/instructions/unit-tests.instructions.md` — `applyTo` フロントマターで、`**/*.test.ts` ファイルに適用されるインストラクションを確認します。

次のセクションで `Code lacks documentation` Issue を cloud agent に割り当てるとき、作成されたプルリクエストに TSDoc のドキュメント コメント、TypeScript の規約、コメント ヘッダーが反映されているか確認してください。後の演習で PR をレビューするときにも、改めて説明します。

## Copilot cloud agent の開発環境をセットアップする

誰が作業する場合でも、コードの作成には通常、適切な状態を保つための環境やセットアップ スクリプトが必要です。ソフトウェア エンジニアのように作業する Copilot にタスクを割り当てる場合も同じです。

Cloud agent は [GitHub Actions][github-actions] を使って作業環境を構築します。`.github/workflows/copilot-setup-steps.yml` に設定した[専用のセットアップ ワークフロー][setup-workflow]を作成すると、作業開始前に必要な開発ツールと依存関係を利用できるようになります。ラボの進行と学習機会を支援するため、このワークフローはあらかじめ設定されています。単一の Astro アプリで使う Node.js、プロジェクトの依存関係、エンドツーエンド テスト用のブラウザー バイナリ、マイグレーションと初期データ投入が済んだ SQLite データベースを利用できます。

```yaml
name: "Copilot Setup Steps"

# リポジトリの「Actions」タブからセットアップ手順をテストできます。
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # この手順に必要な最小限のアクセス許可を設定します。Copilot の操作には専用のトークンが使われます。
    permissions:
      # セットアップ手順の一部としてリポジトリをクローンする（たとえば依存関係をインストールする）場合は、`contents: read` が必要です。ここでクローンしない場合は、手順の完了後に Copilot が自動的にクローンします。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # フロントエンド / アプリのセットアップ - Node.js（アプリ全体は Astro と Drizzle/libSQL で構成されています）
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

      # ビルドとテストでデータを利用できるよう、ローカル SQLite データベースをマイグレーションして初期データを投入します。
      - name: Set up the database
        run: npm run db:setup
```

一般的な GitHub ワークフローと同じように見えますが、いくつか大切な点があります。

- `copilot-setup-steps` という 1 つのジョブが含まれています。このジョブは、Copilot がプルリクエストで作業を始める前に GitHub Actions で実行されます。
- `workflow_dispatch` トリガーが設定されています。リポジトリの **Actions** タブからワークフローを手動で実行できます。Copilot が実行するのを待たずに、正常に動作するか確認できます。

## ドキュメントを追加する

ドキュメントが重要なのは広く理解されていますが、多くのプロジェクトには、古くなった情報しかなかったり、ドキュメントがまったくなかったりします。この種の技術的負債が放置されると、生産性が低下し、コードベースの保守や新しい開発者の受け入れが難しくなります。Copilot はドキュメント作成が得意なため、cloud agent に割り当てるのに適した Issue です。エージェントはバックグラウンドで必要なドキュメントを作成します。後の演習で、その作業をレビューします。

1. 新しいブラウザー タブで github.com のリポジトリを開きます。
2. **Issues** タブを選択します。
3. **New issue** を選択して、新しい Issue のダイアログを開きます。
4. **Blank issue** を選択します。
5. **Title** に `Code lacks documentation` と入力します。
6. **Description** に次の内容を入力します。

    ```plaintext
    関数とメソッドには、必要に応じて TSDoc のドキュメント コメントを含めることが、組織の要件です。しかし、最近の更新ではこの標準が守られていません。動作を明確にするのに役立つドキュメント コメントが含まれるよう、既存のコードを更新してください。
    ```

7. **Create** を選択して Issue を作成します。
8. 右側の **Assign to Copilot** を選択して、割り当てダイアログを開きます。

  ![Issue に Copilot を割り当てる画面](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

  ![Copilot の割り当て詳細](../../../_images/ex4-assign-copilot-details.png)

10. **Pull Requests** タブを選択します。
11. `[WIP]: Code lacks documentation` のようなタイトルが付いた、新しく作成されたプルリクエスト（PR）を開きます。一覧に PR が表示されない場合は、少し待ってからブラウザーを更新します。
12. 数分後、Copilot が todo リストを作成したことを確認できます。

> [!NOTE]
> Copilot の todo リストが PR に表示されるまで、数分かかる場合があります。前に説明したワークフローを実行して環境を作り、プロジェクトを分析し、問題に取り組む方法を検討しています。

13. リストと、Copilot が実行するタスクを確認します。
14. プルリクエストのタイムラインを下にスクロールし、Copilot が Issue の作業を始めたことを示す更新を確認します。
15. **View session** ボタンを選択します。

  ![Copilot セッションの表示](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 表示の更新を確認するには、ウィンドウを再読み込みする必要がある場合があります。

16. ライブ セッションをスクロールして Copilot の作業を確認します。コードを調査して状態を把握し、計画を考えて判断するために一時停止し、コードを作成する様子が確認できます。

作業には数分かかることがあります。Copilot cloud agent の主な目的は、作業を非同期で進め、ユーザーが別のタスクに集中できるようにすることです。この特徴を活用して、もう 1 つのタスクも Copilot cloud agent に割り当てます。その後、アプリに機能を追加する作業を進めます。

## ゲーム詳細ページに関連ゲームのセクションを追加する

前述のとおり、GitHub Copilot cloud agent の大きな利点は作業を分けられることです。デザインチーム向けに関連ゲームのセクションを追加する作業は長時間かからないかもしれませんが、その時間をほかの作業に使えます。Copilot cloud agent に割り当てましょう。

1. github.com のリポジトリに戻ります。
2. **Issues** タブを選択します。
3. **New issue** を選択して、新しい Issue のダイアログを開きます。
4. 空のテンプレートを使うため、**Blank issue** を選択します。
5. **Title** に `Show related games on the game details page` と入力します。
6. **Description** に次の内容を入力します。

    ```markdown
    各ゲームの詳細ページに関連ゲームを表示して、ユーザーがさらにゲームを見つけやすくします。デザインチームは UX を確認し、受け入れテストを行いたいと考えています。要件は次のとおりです。

   - `src/lib/` にデータアクセス ヘルパーを追加します。指定したゲームを除き、同じカテゴリーに属するほかのゲームを返します。
   - ヘルパーを使って、ゲーム詳細ページに「関連ゲーム」セクションを表示します。
   - 関連ゲームがない場合に対応します。
   - 新しいヘルパーのユニットテストを作成します。
   - PR を作成する前に、すべてのテストが成功することを確認します。
    ```

7. **Create** を選択して Issue を作成します。
8. 右側の **Assign to Copilot** を選択して、割り当てダイアログを開きます。

  ![Issue に Copilot を割り当てる画面](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

まもなく、Copilot が作業を始めたことを示す 👀 が Issue の最初のコメントに表示されます。

![Copilot が Issue の作業を開始したことを示す目の絵文字](../../../_images/ex4-issue-eyes-emoji.png)

Copilot は 2 つ目の依頼に取り組んでいます。Copilot cloud agent はソフトウェア エンジニアと同じように作業するため、完了するまで常に監視する必要はありません。完了後にレビューできます。次は、カスタムエージェントの作成と使い方を学びます。

## まとめと次のステップ

このレッスンでは [GitHub Copilot cloud agent][copilot-agents]について学びました。cloud agent に Issue を割り当てて、非同期に作業してもらえます。技術的負債への対応、新機能の作成、あるフレームワークから別のフレームワークへのコード移行などに活用できます。

次の内容を学びました。

- コード生成環境のカスタマイズ
- 操作を安全に行う方法
- 範囲を明確にした Issue の重要性
- Copilot への Issue の割り当て

Cloud agent がバックグラウンドで作業している間に、カスタムエージェントの作成と利用に取り組みます。[Copilot cloud agent では MCP サーバー][cloud-agent-mcp]と、前のモジュールで確認したカスタム インストラクションも利用できます。

## リソース

- [Copilot cloud agent について][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent のセットアップ ワークフローのベスト プラクティス][cloud-agent-best-practices]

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
