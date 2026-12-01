---
title: "演習 1 - カスタム インストラクション（VS Code）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Agent mode →][next-lesson]

生成 AI を使ううえで、コンテキストは重要です。タスクを特定の方法で進める必要がある場合や、Copilot に知っておいてほしい背景情報がある場合は、そのコンテキストを参照できるようにします。Copilot に特定のコンテキストを共有する方法はいくつかあります。なかでも重要なのは[インストラクション ファイル][instruction-files]です。コード生成のガイダンスを伝えるために使います。

この演習では、次の内容を学びます。

- リポジトリのカスタム インストラクションとパスに応じたインストラクション ファイルを通じて、プロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメント標準が Copilot にどのように伝わるかを確認します。
- 現在のインストラクションを使って、フィルター機能用の最初のデータ部分（発行元ヘルパー）を生成します。
- `.github/copilot-instructions.md` にリポジトリ全体に適用する標準を追加します。
- 同じプロンプトをもう一度実行し、生成コードが新しい標準に従う様子を確認します。
- 次の演習で Copilot が最新のガイダンスを使えるよう、インストラクションの変更とフィルター機能を `main` にコミットします。

> [!CAUTION]
> 生成コードが設定した標準から外れる場合があります。Copilot の動作は確定的ではありません。この演習では、インストラクションを更新した後の動作の**傾向**を確認します。生成結果の文字列まで一致させることが目的ではありません。

## インストラクション ファイル

### シナリオ

Tailspin Toys には、開発プロセスのガイドラインと要件があります。たとえば、次のようなものです。

- データ層には必ずユニットテストを用意します。
- UI はダークモードにし、現代的な見た目にします。
- コードには TSDoc のドキュメント コメントを追加します。
- 各ファイルの先頭に、ファイルの役割を説明するコメントを追加します。

インストラクション ファイルを使い、Copilot がこれらの開発習慣に沿ってタスクを実行できるようにします。

### カスタム インストラクション

カスタム インストラクションを使うと、コーディング スタイルや要件に関するコンテキストや希望を Copilot に伝えられます。ライブラリやコーディング規約、コードに含めたいコメントの種類などを指定することで、より適切な提案やコード スニペットを得られます。リポジトリ全体、または特定のファイル種別やタスクに対するインストラクションを作成できます。

インストラクション ファイルには、次の 2 種類があります。

- `.github/copilot-instructions.md` は、リポジトリに対する**すべての**リクエストで Copilot に送信される単一のインストラクション ファイルです。技術スタック、開発中のものの概要、ベスト プラクティスなど、Copilot Chat や CLI からの多くのリクエストに関係するプロジェクト レベルの情報を記載します。
- `.github/instructions/*.instructions.md` は、特定のタスクやファイル種別に適用するインストラクション ファイルです。TypeScript や Astro などの言語、UI コンポーネントやユニットテストの作成などのタスクに関するガイドラインを記載できます。

> [!NOTE]
> IDE で作業する場合、インストラクション ファイルは Copilot Chat のコード生成にのみ使われ、コード補完や次の編集候補には使われません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、リポジトリ レベルのインストラクションと、`applyTo` フロントマターを持つ `*.instructions.md` ファイルの両方を使います。
>
> Copilot は AGENTS.md や CLAUDE.md など、ほかの形式のインストラクション ファイルにも対応しています。[対応するインストラクション ファイル][custom-instructions-support]をご覧ください。

### インストラクション ファイルを管理するためのベスト プラクティス

インストラクション ファイルの作成について詳しく説明することは、このワークショップの範囲外です。ただし、サンプル プロジェクトには代表的な構成を示す例が含まれています。基本的には、次の点を意識してください。

- `copilot-instructions.md` には、作成するものやプロジェクト構成、全体に適用するコーディング標準など、プロジェクト レベルのガイダンスを記載します。
- `*.instructions.md` はユニットテスト、Astro コンポーネント、データ層などのファイル種別、または特定のタスクに関する指示に使います。
- 自然な言葉で、明確なガイダンスとコードの良い例・悪い例を示します。

インストラクション ファイルの作成方法は 1 つではありません。AI の使い方と同様、プロジェクトやシナリオに合わせて試しながら見つけてください。

> [!TIP]
> GitHub Copilot を使うプロジェクトには、十分なインストラクション ファイルを用意しましょう。このプロジェクトには、[UI の更新][ui-instructions]や [Astro][astro-instructions] など、さまざまなタスク向けのファイルがあります。
>
> Copilot にインストラクション ファイルを生成してもらうこともできます。操作は利用する環境によって異なります（たとえば VS Code の **Configure Chat → Generate Agent Instructions**、Copilot CLI の `/init` など）。必要な場合は、利用中の環境に対応するレッスンで説明します。
>
> テンプレートや出発点を探している場合は、インストラクション ファイルやカスタムエージェントなどのリソースをまとめたリポジトリ [awesome-copilot][awesome-copilot] をご覧ください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム インストラクション ファイルを確認する

このリポジトリに含まれるインストラクション ファイルを確認してください。共通の `copilot-instructions.md` と、さまざまなタスク用の `*.instructions.md` ファイルがあります。エディターまたは GitHub の Web UI で開きます。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの簡単な説明と、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** の下には **GitHub Actions Workflows** のガイダンスもあります。これらは Copilot とのあらゆるやり取りに適用されます。
3. `.github/instructions` フォルダーを開いて内容を確認します。Astro ファイル、Drizzle データ層、テストなどのインストラクションがあります。
4. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドが、適用対象のファイルを決める glob（リポジトリのルートからの相対パス）です。ここでは、`**/*.test.ts` に一致する TypeScript のテスト ファイルが対象です。
5. このプロジェクトのユニットテスト作成に関するインストラクションを確認します。
6. 最後に `.github/instructions/drizzle.instructions.md` の末尾までスクロールします。`unit-tests.instructions.md` などのインストラクション ファイルや、プロジェクト内の既存ファイルへのリンクがあります。大きなインストラクションを小さな再利用可能ファイルに分け、コード生成の例を Copilot に示せます（ここにあるパスはリポジトリのルートではなく、インストラクション ファイルからの相対パスです）。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはプロジェクトのコーディング標準が記載されていますが、コード内のドキュメントはまだ必須ではありません。次の手順で、TSDoc のドキュメント コメントとファイル コメント ヘッダーのルールを追加します。

## 変更用のブランチを作成する

ベスト プラクティスに従い、変更用のブランチを作成します。

1. 前の演習で使った Codespace に戻ります。
2. <kbd>Control</kbd>+<kbd>`</kbd>（Mac）または <kbd>Ctrl</kbd>+<kbd>`</kbd>（Windows/Linux）を押して、新しいターミナルを開きます。
3. 新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions
   ```

## インストラクションを更新する**前**に Copilot Chat を使う

> [!TIP]
> **Copilot Chat を開く**
>
> 次の演習を始める前に Codespace に戻り、Copilot Chat パネルを開き、**New Chat** を選択して新しい会話を始めます。モードとモデルの選択は演習によって異なります。必要な場合は各手順で説明します。

カスタム インストラクションの効果を確認するため、まず現在のインストラクション ファイルを使ってプロンプトを送ります。その後ファイルを更新し、同じプロンプトを再送信して結果の違いを見ます。

1. 以前の演習で開いたエディター タブを閉じ、Copilot に必要なコンテキストだけが渡るようにします。
2. `src/lib/publishers.ts` を開き、ヘルパーの配置場所を Copilot に示します。
3. Chat ビューのエージェント ドロップダウンから **Agent** を選択し、Copilot がファイルの変更を適用できるようにします。

   ![Chat ビューのエージェント選択メニュー](../../../_images/shared-chat-mode-selector.png)

4. 次のプロンプトを送信します。

   ```plaintext
   src/lib/publishers.ts を作成または更新し、各発行元の名前と ID を含む一覧を返すデータアクセス ヘルパーを追加してください。ファイルの変更を適用してください。
   ```

5. Copilot はプロジェクトを調べてコードを更新します。多くの場合、ヘルパー ファイルとテストの両方が変更されます。
6. 提案されたヘルパーが、最初の引数に `db` クライアントを受け取り、型付きの発行元配列を返す関数であることを確認します。これは `src/lib/*.ts` に適用される `.github/instructions/drizzle.instructions.md` のデータ層規約に従っています。
7. 提案されたコードに TSDoc のドキュメント コメントとファイル レベルのコメント ヘッダーが**ない**ことを確認します。

> [!CAUTION]
> Copilot は確率的に動作するため、指示しなくてもドキュメント コメントを追加する可能性があります。その場合でも問題ありません。インストラクションを更新した後に動作の一貫性が高まることが、この演習の目的です。

## リポジトリ全体に適用する標準を追加する

前述のとおり、`.github/copilot-instructions.md` は Copilot にプロジェクト レベルの情報を伝えるファイルです。リポジトリのコーディング標準にルールを追加し、より良いコード提案が得られるようにしましょう。

1. `.github/copilot-instructions.md` をもう一度開きます。
2. 27 行目付近にある **Code formatting requirements** セクションを見つけます。プロジェクトのコーディング標準が記載されていますが、コード内ドキュメントのルールはありません。そのため、生成されたヘルパーにドキュメント コメントがありませんでした。
3. 既存の標準の直後に、次の Markdown の行を追加して、ファイル コメント ヘッダーと TSDoc のドキュメント コメントを Copilot に指示します。

   ```markdown
   - エクスポートされたすべての関数に、目的、パラメーター、戻り値を説明する TSDoc コメントを記載します。
   - import やコードより前に、ファイルの役割を説明するコメント ブロックを追加します。
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで見たように、インストラクション ファイルはリポジトリ レベル（`.github/copilot-instructions.md`）で全体に適用することも、特定の言語、ファイル種別、タスク向けの `*.instructions.md` として作成することもできます。今回追加したドキュメント コメントのルールのような、プロジェクト全体の標準にはリポジトリ レベルのファイルが適しています。

## プロンプトを再実行して変化を確認する

1. Copilot Chat に戻り、**New Chat** を選択して会話を新しくします。
2. Copilot が正しいファイルを対象にするよう、もう一度 `src/lib/publishers.ts` を開きます。
3. 前と**同じプロンプト**を送信します。

   ```plaintext
   src/lib/publishers.ts を作成または更新し、各発行元の名前と ID を含む一覧を返すデータアクセス ヘルパーを追加してください。ファイルの変更を適用してください。
   ```

4. 今回は、提案されたファイルの先頭に次のようなコメント ブロックがあることを確認します。

   ```typescript
   /**
    * Tailspin Toys クラウドファンディング プラットフォーム向けの発行元データアクセス ヘルパーです。
    * データベースから発行元の情報を取得する関数を提供します。
    */
   ```

5. 提案された関数に、次のような TSDoc コメントが含まれていることを確認します。

   ```typescript
   /**
    * すべての発行元について、ID と名前の一覧を返します。
    *
    * @param db - Drizzle データベース クライアントです。
    * @returns 発行元オブジェクトの配列に解決される Promise です。
    */
   ```

Copilot を導いて新しいプロジェクト標準に従わせ、次の演習で使うコードに適用しました。

## インストラクションをコミットしてブランチをプッシュする

インストラクション ファイルもリポジトリ内のほかのファイルと同じように、ソース管理で扱います。変更をコミットしてリポジトリにプッシュしましょう。

1. <kbd>Control</kbd>+<kbd>`</kbd>（Mac）または <kbd>Ctrl</kbd>+<kbd>`</kbd>（Windows/Linux）を押して、新しいターミナルを開きます。
2. ターミナルで次を実行し、インストラクションとヘルパーの変更が存在することを確認します。

   ```bash
   git status
   ```

3. ターミナルでインストラクションの変更とヘルパーの基礎実装に関するすべてのファイルをステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # git status にテストなどの関連ファイルが表示された場合は、それらも追加します。
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. ターミナルでブランチをリポジトリにプッシュします。

   ```bash
   git push -u origin custom-instructions
   ```

## プルリクエストを作成してマージする

ブランチをプッシュしたら、バックログにあるドキュメント標準の Issue に関連付けてプルリクエストを作成します。手動で操作することもできますが、プロジェクトに接続済みの GitHub ツールを使って Copilot に依頼できます。該当する Issue を探し、Issue を解決する PR を作成してから、マージを依頼しましょう。

> [!NOTE]
> この演習では、Copilot が初めて GitHub 上で操作します。プロジェクト テンプレートには GitHub のツールがあらかじめ設定されているため、追加のセットアップは不要です。Copilot が初めてツールを使うときに、VS Code で GitHub へのサインインが求められる場合があります。画面の手順に従って認証してください。後の演習で、この接続の仕組みである Model Context Protocol（MCP）を学びます。

1. Codespace で Copilot Chat を開きます。
2. <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd>（Mac）または <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd>（Windows/Linux）を押して Copilot Chat ビューを開き、エージェント選択メニューで **Agent** が選択されていることを確認します。
3. インストラクション ファイルの更新と発行元ヘルパーの基礎実装の両方を説明する、現在のブランチからの PR を作成するよう Copilot に依頼します。

   ```plaintext
   インストラクション ファイルを更新する Issue を見つけてください。現在のブランチから新しい PR を作成し、その Issue をクローズすることと、今後のフィルター機能のために発行元ヘルパーの基礎実装も追加したことを明記してください。
   ```

4. Copilot が Issue を探して PR を作成します。
5. Copilot が GitHub 操作の実行許可を求めたら、コマンドを確認し、問題がなければ **Allow** を選択します。
6. PR が作成されたら、次のプロンプトでマージしてローカル ブランチを `main` に戻すよう依頼します。

   ```plaintext
   PR を main にマージしてください。その後、ローカルで main に戻り、最新のコードをプルして同期してください。
   ```

7. Copilot が GitHub 操作やシェル コマンドの実行許可を求めたら、コマンドを確認し、問題がなければ **Allow** を選択します。

GitHub Copilot の支援でプルリクエストを作成し、マージできました。

## まとめと次のステップ

このプロジェクトのインストラクション ファイルから Copilot がコンテキストを取得する方法を確認し、VS Code の Copilot Chat で次の作業を行いました。

- 既存のインストラクションを使ってコード生成プロンプトを送り、Copilot の出力を確認しました。
- `.github/copilot-instructions.md` にリポジトリ全体に適用する標準を追加しました。
- 同じプロンプトを再送信し、提案されたコードが新しい標準に従う様子を確認しました。
- 次の演習の基礎にできるよう、インストラクションの変更とヘルパーを `main` にコミットしました。

次は [agent mode][next-lesson]でインストラクションを使い、Copilot にコードベース全体にわたる新機能を追加してもらいます。

## リソース

- [GitHub Copilot のカスタマイズに使うインストラクション ファイル][instruction-files]
- [カスタム インストラクション作成のベスト プラクティス][instructions-best-practices]
- [Copilot 向けのより良いカスタム インストラクションを書く 5 つのヒント][copilot-instructions-five-tips]
- [GitHub Copilot の個人用カスタム インストラクション][personal-instructions]
- [Awesome Copilot — インストラクション ファイルなどのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
[awesome-copilot]: https://awesome-copilot.github.com/
