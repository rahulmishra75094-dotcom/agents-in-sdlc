---
title: "演習 1 - カスタム インストラクション（Cloud agent）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Copilot cloud agent →][next-lesson]

生成 AI を使ううえで、コンテキストは重要です。タスクを特定の方法で進める必要がある場合や、Copilot に知っておいてほしい背景情報がある場合は、そのコンテキストを参照できるようにします。[インストラクション ファイル][instruction-files]を使うと、Copilot は「何を」するかだけでなく、「どのように」作業するかも理解できます。

この演習では、次の内容を学びます。

- リポジトリのカスタム インストラクションとパスに応じたインストラクション ファイルを通じて、プロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメント標準が Copilot にどのように伝わるかを確認します。
- `.github/copilot-instructions.md` にリポジトリ全体に適用する標準を追加します。

> [!NOTE]
> VS Code や CLI のハーネスとは異なり、この演習では変更前後のプロンプトを実行しません。Copilot cloud agent は GitHub Issue に対して非同期に動作するため、リアルタイムで並べて効果を示すのは困難です。このハーネスの後半で、cloud agent が作成したプルリクエストをレビューするときに、インストラクション ファイルの効果を確認できます。

## インストラクション ファイル

### シナリオ

Tailspin Toys には、開発プロセスに関するガイドラインと要件があります。たとえば、次のようなものです。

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

## リポジトリ全体に適用する標準を追加する

ここで行う編集は 1 つです。コード内のドキュメントを TSDoc のドキュメント コメントとファイル レベルのコメント ヘッダーで記述するという標準を追加します。このハーネスの後半で Issue を割り当てると、cloud agent はこの標準を使います。

編集の前に、作業用のブランチを作成します（cloud agent は Issue の対象ブランチにあるインストラクションを読み取りますが、ここでは変更を整理してコミットします）。

1. Codespace のターミナルで、新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

前述のとおり、`.github/copilot-instructions.md` は Copilot にプロジェクト レベルの情報を伝えるファイルです。リポジトリのコーディング標準にルールを追加し、より良いコード提案が得られるようにしましょう。

1. `.github/copilot-instructions.md` をもう一度開きます。
2. 27 行目付近にある **Code formatting requirements** セクションを見つけます。プロジェクトのコーディング標準が記載されていますが、コード内ドキュメントのルールはありません。そのため、生成されたヘルパーにドキュメント コメントがありませんでした。
3. 既存の標準の直後に、次の Markdown の行を追加して、ファイル コメント ヘッダーと TSDoc のドキュメント コメントを Copilot に指示します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで見たように、インストラクション ファイルはリポジトリ レベル（`.github/copilot-instructions.md`）で全体に適用することも、特定の言語、ファイル種別、タスク向けの `*.instructions.md` として作成することもできます。今回追加したドキュメント コメントのルールのような、プロジェクト全体の標準にはリポジトリ レベルのファイルが適しています。

## インストラクションの変更をコミット、プッシュ、マージする

Cloud agent は、Issue の対象ブランチにあるインストラクション ファイルを読み取ります。次の演習で Copilot に Issue を割り当てると、Copilot は `main` からブランチを作成します。そのため、cloud agent にインストラクションを適用するには、変更を `main` に反映する必要があります。

1. ステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチをプッシュします。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. github.com で `custom-instructions-cloud` から `main` へのプルリクエストを作成し、マージします。次の演習で Issue に割り当てたとき、cloud agent はこのインストラクションを読み取ります。

> [!TIP]
> このワークショップで `main` を直接使う場合は、ブランチを省略して `main` にコミットしてもかまいません。実際のプロジェクトでの手順を体験できるよう、ここではブランチを使っています。

## まとめと次のステップ

このプロジェクトのインストラクション ファイルを調べ、`.github/copilot-instructions.md` にリポジトリ全体に適用する標準を追加しました。このハーネスの残りで cloud agent が作成するプルリクエストに、この標準が反映されます。

次は [Copilot cloud agent に最初の Issue を割り当てます][next-lesson]。

## リソース

- [GitHub Copilot のカスタマイズに使うインストラクション ファイル][instruction-files]
- [カスタム インストラクション作成のベスト プラクティス][instructions-best-practices]
- [Copilot 向けのより良いカスタム インストラクションを書く 5 つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot — インストラクション ファイルなどのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
