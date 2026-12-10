---
title: "エクササイズ 1 - カスタム指示 (Cloud agent)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Copilot cloud agent →][next-lesson]

生成 AI を使うときは、コンテキストが重要です。タスクを特定の方法で実行したい場合や、Copilot に背景情報を伝えたい場合は、そのコンテキストを利用できるようにします。[指示ファイル][instruction-files]を使うと、Copilot に何をしてほしいかだけでなく、どのように実行してほしいかも伝えられます。

このエクササイズでは、次の操作を行います。

- リポジトリのカスタム指示とパス指定の指示ファイルを使って、プロジェクト固有のコンテキスト、コーディングガイドライン、ドキュメント標準を Copilot に伝える方法を確認します。
- `.github/copilot-instructions.md` にリポジトリ全体に適用する標準を追加します。

> [!NOTE]
> VS Code や CLI の実行環境と異なり、ここではプロンプトの変更前後を比較しません。Copilot cloud agent は GitHub issue を非同期で処理するため、リアルタイムに並べて効果を示すのが難しいからです。後のエクササイズで cloud agent が作成したプルリクエストをレビューするときに、指示ファイルの影響を確認します。

## 指示ファイル

### シナリオ

Tailspin Toys には、開発プラクティスに関するガイドラインと要件があります。

- データレイヤーには、必ずユニットテストを用意します。
- UI はダークモードで、現代的な印象にします。
- TSDoc のドキュメントコメントをコードに追加します。
- 各ファイルの先頭に、ファイルの役割を説明するコメントブロックを追加します。

指示ファイルを使い、これらのプラクティスに沿ってタスクを実行するための情報を Copilot に伝えます。

### カスタム指示

カスタム指示を使うと、コーディングスタイルや要件を Copilot に伝え、より適切な提案やコードを生成できるようにします。規約、ライブラリ、コメントの書き方などを指定できます。リポジトリ全体や、特定のファイル種別に指示を適用できます。

指示ファイルには、次の 2 種類があります。

- `.github/copilot-instructions.md` は、リポジトリへの**すべての**リクエストで Copilot に送られます。技術スタック、プロジェクトの概要、ベストプラクティス、全般的なガイダンスなど、ほとんどのチャットや CLI のリクエストに関連する情報を記載します。
- `.github/instructions/*.instructions.md` は、特定のタスクやファイル種別に利用します。TypeScript や Astro などの言語、UI コンポーネントの作成、ユニットテストの追加に関するガイドラインを記載できます。

> [!NOTE]
> IDE では、指示ファイルは Copilot Chat のコード生成にのみ使われ、コード補完や次の編集候補には使われません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、リポジトリレベルの指示と、`applyTo` frontmatter を持つ `*.instructions.md` ファイルの両方をコード生成に使います。
>
> Copilot は AGENTS.md や CLAUDE.md など、ほかの規格の指示ファイルにも対応しています。[カスタム指示のサポート情報][custom-instructions-support]を参照してください。

### 指示ファイルを管理するためのベストプラクティス

指示ファイルの作成に関する詳しい説明はこのワークショップの範囲外ですが、サンプルプロジェクトには代表的な方法が含まれています。

- `copilot-instructions.md` には、構築中のもの、プロジェクトの構造、全体的なコーディング標準など、プロジェクトレベルのガイダンスを記載します。
- `*.instructions.md` ファイルには、ユニットテスト、Astro コンポーネント、データレイヤーなどのファイル種別やタスクに固有の指示を記載します。
- 自然な言葉で、明確なガイダンスと、コードの望ましい例・望ましくない例を示します。

指示ファイルの作り方は 1 つではありません。AI の使い方と同様に、試しながらプロジェクトに合った方法を見つけてください。

> [!TIP]
> GitHub Copilot を使うプロジェクトには、十分な指示ファイルを用意することをお勧めします。このプロジェクトには [UI の更新][ui-instructions]や [Astro][astro-instructions]など、さまざまなタスクに対応するファイルがあります。
>
> Copilot に指示ファイルを作成してもらうこともできます。VS Code では **Configure Chat → Generate Agent Instructions**、Copilot CLI では `/init` など、環境によって操作が異なります。各環境のレッスンで関連する機能を説明します。
>
> テンプレートや出発点を探す場合は、指示ファイルやカスタムエージェントなどを集めた [awesome-copilot][awesome-copilot] を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム指示ファイルを確認する

このリポジトリに含まれる指示ファイルを確認します。コアの `copilot-instructions.md` と、各種タスク用の `*.instructions.md` ファイルがあります。エディターまたは GitHub の Web UI で開いてください。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの概要と、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** 内の **GitHub Actions Workflows** の指示も確認します。これらは Copilot とのすべてのやり取りに適用されます。
3. `.github/instructions` フォルダーを開いて確認します。Astro、Drizzle データレイヤー、テストなどの指示があります。
4. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドが、適用対象を決める glob です。ここでは、`**/*.test.ts` に一致する TypeScript のテストファイルなどが対象になります。
5. このプロジェクトでユニットテストを作成する場合の固有の指示を確認します。
6. `.github/instructions/drizzle.instructions.md` を開いて末尾までスクロールします。`unit-tests.instructions.md` などのほかの指示ファイルや、プロジェクトの既存ファイルへのリンクを確認します。指示を小さな再利用可能ファイルに分け、Copilot が参照できる例を示せます (リンクのパスはリポジトリのルートではなく、指示ファイルの場所からの相対パスです)。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはプロジェクトのコーディング標準が記載されていますが、コード内のドキュメントについての要件はまだありません。次の手順で TSDoc コメントとファイルヘッダーの規則を追加します。

## リポジトリ標準を追加する

ここで行う編集は 1 つです。新たに生成するコードに TSDoc コメントとファイルヘッダーを追加するという、プロジェクト全体のルールを設定します。後のエクササイズで issue を割り当てると、cloud agent はこの指示を参照します。

まず、作業用のブランチを作成します。cloud agent は issue の対象ブランチから指示を読み込みますが、変更をきれいにコミットしておきます。

1. Codespace のターミナルで新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

`.github/copilot-instructions.md` は、プロジェクト全体の情報を Copilot に提供します。コードの提案を改善するため、コーディング標準を記述します。

1. `.github/copilot-instructions.md` を再度開きます。
2. **Code formatting requirements** セクション (27 行目付近) を見つけます。既存のコーディング標準に、コード内ドキュメントの規則がないことを確認します。
3. 既存の標準の直後に、ファイルのコメントヘッダーと TSDoc コメントを追加する次の行を挿入します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで学んだように、リポジトリ全体の指示は `.github/copilot-instructions.md` に、言語やファイル種別、タスクに固有の指示は `*.instructions.md` に置けます。ドキュメントコメントのルールのようなプロジェクト全体の標準には、リポジトリレベルのファイルが適しています。

## 指示の変更をコミット、プッシュ、マージする

cloud agent は issue が対象とするブランチの指示ファイルを読み込みます。次のエクササイズで Copilot に割り当てる issue は `main` からブランチを作成するため、指示の変更を `main` にマージしておく必要があります。

1. ステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチをプッシュします。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. github.com で `custom-instructions-cloud` から `main` へのプルリクエストを開き、マージします。次のエクササイズで issue を割り当てると、cloud agent はこの指示を読み込みます。

> [!TIP]
> ワークショップで `main` に直接作業したい場合は、ブランチの手順を省略して `main` に直接コミットできます。ここでは実際のプロジェクトに近い手順を学ぶため、ブランチを使っています。

## まとめと次のステップ

このプロジェクトで Copilot が指示ファイルを読み込む仕組みを確認し、`.github/copilot-instructions.md` にリポジトリ全体の標準を追加しました。以降の演習で cloud agent が作成するプルリクエストに、この標準が反映されます。

次は、Copilot cloud agent に最初の issue を割り当てます。[エクササイズ 2 - Copilot cloud agent][next-lesson]に進みます。

## リソース

- [GitHub Copilot のカスタマイズに使う指示ファイル][instruction-files]
- [カスタム指示を作成するベストプラクティス][instructions-best-practices]
- [Copilot のカスタム指示を改善する 5 つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot — 指示ファイルなどのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
