---
title: "レッスン 5 - quality-checks スキルをカスタマイズして使う"
description: "既存の quality-checks スキルを確認し、レポート形式をカスタマイズして、フィルター機能を検証します。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

コードを書くことだけが開発ではありません。手動でコードの動作を確認し、インストラクション ファイルを使って規約に従うようにしました。では、テスト、lint、その他の継続的インテグレーション（CI）関連の作業はどうでしょうか。

このような作業には**エージェント スキル**が適しています。スキルは、こうした操作を正しく実行する方法を Copilot が理解するのに役立ちます。

このレッスンでは、次の内容を学びます。

- 既存の `quality-checks` スキルを確認します。
- 結果の形式をカスタマイズします。
- スキルを再読み込みして実行します。

## シナリオ

Tailspin Toys では、ユニットテスト、lint、型チェックに `quality-checks` スキルを使っています。チームは、結果を読みやすくするためにレポートを改善したいと考えています。

## インストラクション、スクリプト、リソース

エージェント スキルは、再利用可能なタスクのインストラクション、実行可能なスクリプト、サポート リソースをまとめ、必要なときにエージェントが読み込めるようにします。スキルの中心となるのは、スキル名のフォルダーと、その中に置かれた `SKILL.md` という Markdown ファイルです。Markdown には、スキルの名前と説明を定義するフロントマター、機能の概要、呼び出すべきタイミングのガイダンスを記載します。必要に応じて、フォルダー内にスクリプトやその他のリソース用のサブフォルダーを作成できます。

> [!NOTE]
> スキルに追加のファイルやフォルダーは必須ではありません。Tailspin Toys の `quality-checks` スキルは、プロジェクトにすでにあるコマンドを使うため、`SKILL.md` だけで構成されています。

スキルは、チームで共有・再利用するプロジェクト内の `.github/skills` フォルダーか、ユーザーの `~/.copilot/skills` フォルダーに配置できます。

## スキルを確認する

Tailspin Toys のチームがユニットテスト、lint、型チェックの実行用に作成した `quality-checks` スキルを確認しましょう。

1. Codespace に戻ります。Codespaces エディターで `.github/skills/quality-checks/SKILL.md` を開きます。
2. 先頭の `name` と `description` を読みます。説明によって、Copilot はスキルを使うタイミングを判断できます。
3. インストラクションを読み、Copilot をテストと lint の実行に導く方法を確認します。
4. スキルに **Results output formatting** セクションがまだないことを確認します。

## 変更を加える前にスキルを実行する

スキルは Copilot CLI から直接呼び出すことも、自然言語で実行を依頼することもできます。3 つのチェックを実行するよう Copilot に依頼します。

1. フィルター機能の会話に戻り、Interactive モードであることを確認します。
2. 次のプロンプトを使います。

   ```plaintext
   quality-checks スキルを実行し、ユニットテスト、lint、型チェックを行ってください。
   ```

3. 最後に表示されるレポートを確認します。

## レポートをカスタマイズする

何を実行したか、成功したか、ツールが実際に報告した内容を示す、より詳しいレポートにしたいと考えています。レポートを作成するようスキルを更新しましょう。

1. `.github/skills/quality-checks/SKILL.md` に戻ります。
2. 次のセクションをファイルの末尾に追加します。

   ```markdown
   ## 結果の出力形式

   完了後、実行した各コマンドと、成功、失敗、ブロックのいずれかを報告します。ツールが報告した場合に限り、テスト数、所要時間、エラー、警告、その他の指標を含めます。失敗やブロックに対する次の対応を明示し、スキップまたは未完了のチェックを成功と説明しないでください。
   ```

3. ファイルは自動的に保存されます。

## 更新したスキルを実行する

変更を加えました。動作を確認しましょう。Copilot CLI は、会話を再起動せずに編集したスキルを再読み込みできます。

1. 次を入力します。

   ```plaintext
   /skills reload
   ```

2. 前とまったく同じプロンプトを使います。

   ```plaintext
   quality-checks スキルを実行し、ユニットテスト、lint、型チェックを行ってください。
   ```

3. 最後に表示されるレポートを確認し、最初のレポートと比べます。

## まとめと次のステップ

既存のエージェント スキルをカスタマイズして使いました。このレッスンでは、次の内容を行いました。

- ユニットテスト、lint、型チェック用の `quality-checks` スキルを確認しました。
- 結果の形式をカスタマイズしました。
- スキルを再読み込みして実行しました。

この変更は、フィルター機能とともに機能 PR に含めます。次は、[Playwright MCP サーバー][next-lesson]を使って Copilot にサイトを直接操作させます。

## そのほかのスキルの例

次のコミュニティの例は参考資料であり、追加のタスクではありません。

- [Agent Skills 仕様][skill-spec]
- [コントリビューションのワークフロー: `make-repo-contribution`][contribution-example]
- [要件ドキュメント: `prd`][prd-example]
- [図とエクスポート スクリプト: `drawio`][drawio-example]
- [ブラウザー テスト: `webapp-testing`][browser-example]

[previous-lesson]: ../4-custom-instructions/
[next-lesson]: ../6-mcp-playwright/
[skill-spec]: https://agentskills.io/specification
[contribution-example]: https://github.com/github/awesome-copilot/tree/main/skills/make-repo-contribution
[prd-example]: https://github.com/github/awesome-copilot/tree/main/skills/prd
[drawio-example]: https://github.com/github/awesome-copilot/tree/main/skills/drawio
[browser-example]: https://github.com/github/awesome-copilot/tree/main/skills/webapp-testing
