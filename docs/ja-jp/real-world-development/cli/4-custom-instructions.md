---
title: "レッスン 4 - カスタム インストラクションで Copilot を導く"
description: "リポジトリのインストラクションを確認し、ドキュメント標準を追加して、フィルター機能のコードに適用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

生成 AI を使ううえで、コンテキストは重要です。タスクを特定の方法で進める必要がある場合は、そのガイダンスを Copilot が参照できるようにします。[インストラクション ファイル][instruction-files]では、必要なコードの「内容」だけでなく「構成方法」も説明できます。フィルター機能を作成したので、Copilot が使ったインストラクションを確認し、ドキュメント標準を追加して、コードに適用しましょう。

このレッスンでは、次の内容を学びます。

- リポジトリのインストラクションやパスに応じたインストラクション ファイルが、エージェントにどのように渡されるかを確認します。
- コーディング標準が守られるように、インストラクション ファイルを更新します。
- インストラクション ファイルがコードに与える影響を確認します。

## シナリオ

Tailspin Toys には、開発プロセスのガイドラインと要件があります。たとえば、次のようなものです。

- コメントには、コードの内容を繰り返すのではなく、意図や自明でない判断を説明します。
- `db/` と `src/lib/` にあるエクスポートされた関数には、目的、パラメーター、戻り値を説明する TSDoc/JSDoc を記載します。該当する場合は、注入可能な `db` 引数も含めます。
- 再利用可能な Astro コンポーネントには `Props` の契約を記載し、関連コードが変更された際にコメントも最新の状態に保ちます。
- 既存の書式と lint のガイダンスを維持します。

インストラクション ファイルを使い、Copilot がこれらの開発習慣に沿って作業できるようにします。

## インストラクション ファイル

カスタム インストラクションを使うと、コーディング スタイルや要件に関するコンテキストや希望を Copilot に伝えられます。ライブラリやコーディング規約、コードに含めたいコメントの種類などを指定することで、より適切な提案やコード スニペットを得られます。リポジトリ全体、または特定のファイル種別やタスクに対するインストラクションを作成できます。

インストラクション ファイルには、次の 2 種類があります。

- `.github/copilot-instructions.md` は、リポジトリに対する**すべての**リクエストで Copilot に送信される単一のファイルです。多くのリクエストに関係するプロジェクト レベルの情報を記載します。
- `.github/instructions/*.instructions.md` は、特定の言語、ファイル種別、タスクに関するガイドラインを記載します。

> [!NOTE]
> ほかのインストラクション形式への対応状況は、利用する環境によって異なります。特定の形式を使う前に、[カスタム インストラクションの対応状況][custom-instructions-support]を確認してください。

## このプロジェクトのカスタム インストラクション ファイルを確認する

作業を始めやすいよう、スターター プロジェクトにはすでにインストラクション ファイルが含まれています。変更を加える前に、既存のファイルを確認して効果を見てみましょう。

1. Codespace に戻ります。
2. Codespaces エディターで（ターミナルではなく）`.github/copilot-instructions.md` を開きます。
3. プロジェクトの簡単な説明とコーディング ガイダンスを確認します。これらのインストラクションは、このリポジトリにおける Copilot とのすべてのやり取りに適用されます。
4. `.github/instructions` フォルダーを開いて内容を確認します。Astro ファイル、Drizzle データ層、テストなどのインストラクションがあります。
5. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドが、インストラクションの適用対象を決める glob です。
6. `.github/instructions/drizzle.instructions.md` を開き、ほかのインストラクション ファイルや既存プロジェクト ファイルへのリンクを確認します。大きなインストラクションを再利用可能な小さなファイルに分け、コード生成の例を Copilot に示せます。

## チームのガイダンスに合わせてインストラクション ファイルを更新する

既存ファイルは良い出発点ですが、追加が必要です。主要な `copilot-instructions.md` ファイルを編集し、新しく生成される TypeScript に TSDoc コメントを追加するルールを設定しましょう。

1. `.github/copilot-instructions.md` で **Code formatting guidance** というセクションを見つけます。35 行目付近にあります。
2. 最後の箇条書きとして、次の内容を追加します。

   ```markdown
   - 新しく作成する TypeScript には、ドキュメントとして TSDoc コメントを含めます。
   ```

ファイルは自動的に保存されます。

## 更新したガイダンスを使う

Copilot CLI は会話の開始時にリポジトリのインストラクションを読み込みます。更新したインストラクションを保存した後、会話を終了してフィルター機能の会話を再開すると、機能のコンテキストを保ったまま新しいガイダンスが読み込まれます。

1. フィルター機能の会話が開いている場合は、`/exit` を入力して終了します。Copilot CLI は会話を自動的に保存します。
2. リポジトリのルートで `game-filters-cli` ブランチにいることを確認し、保存した会話を再開します。

   ```bash
   copilot --resume
   ```

   プロンプトが表示されたらフィルター機能の会話を選択し、`game-filters-cli` ブランチがチェックアウトされていることを確認します。
3. 次のプロンプトで、更新したガイダンスを適用するよう Copilot に依頼します。

   ```plaintext
   インストラクションとコード ガイダンスを更新しました。生成したコードをガイダンスに従うように更新してもらえますか。
   ```

4. `/diff` を入力し、変更された TypeScript ファイルを確認します。追加された TSDoc コメントがコードを正確に説明していることを確認します。

## まとめと次のステップ

Copilot CLI がインストラクション ファイルからコンテキストを取得する方法を確認し、機能に新しい標準を適用しました。このレッスンでは、次の内容を行いました。

- リポジトリのインストラクションやパスに応じたインストラクション ファイルがエージェントに渡される方法を確認しました。
- コーディング標準が守られるようにインストラクション ファイルを更新しました。
- インストラクション ファイルがコードに与える影響を確認しました。

次は、再利用可能な `quality-checks` スキルを[カスタマイズして実行し][next-lesson]、lint とテストが一貫して実行されるようにします。

## リソース

- [Copilot CLI にカスタム インストラクションを追加する][instruction-files]
- [カスタム インストラクションの対応状況][custom-instructions-support]
- [カスタム インストラクション作成のベスト プラクティス][instructions-best-practices]
- [Awesome Copilot — インストラクション ファイルなどのリソース集][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
