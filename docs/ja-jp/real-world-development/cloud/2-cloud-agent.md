---
title: "エクササイズ 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム指示][previous-lesson] |
|:--|

技術的負債に悩んでいない組織はほとんどありません。未解決のセキュリティ問題、更新が必要なレガシーコード、実装する時間がなくバックログに残った機能などがあります。GitHub Copilot cloud agent は、コードの更新や機能追加などのタスクを自律的に実行します。作業が完了すると、人間の開発者がレビューできるドラフト PR を作成します。面倒な作業を委任して開発を加速し、より大きな課題に集中できます。

このエクササイズでは、Copilot cloud agent について次の内容を学びます。

- コード生成環境のカスタマイズ。
- 操作が安全に行われるようにする方法。
- issue の範囲を明確に定める重要性。
- issue を Copilot に割り当てる方法。

## シナリオ

Tailspin Toys には、解決したい技術的負債があります。最初のサイトを開発した委託先がドキュメントを残しておらず、コードの説明がまったくありません。まず、アプリケーションのエクスポート関数すべてに TSDoc のドキュメントコメントを追加します。

また、デザインチームはゲームを見つけやすくしたいと考えています。各ゲームの詳細ページに、同じカテゴリのほかのゲームを表示して、ユーザーが閲覧を続けられるようにします。洗練された実装でなくても、UX の受け入れテストに使えるものを求めています。この作業は現在ブロックされていますが、ほかに優先度の高い issue があります。

どちらも、優先順位が下がりやすいタスクです。Copilot cloud agent に割り当てれば、開発者が別の作業を進めている間に非同期で処理し、後から成果をレビューできます。

## GitHub Copilot cloud agent について

[GitHub Copilot cloud agent][cloud-agent-overview] は、人間の開発者のようにバックグラウンドで作業を実行します。[GitHub issue を Copilot に割り当てる][assign-issue]など、複数の方法でタスクを依頼できます。割り当て後、Copilot は進行状況を追跡するドラフトのプルリクエストを作成し、環境を準備して、タスクに取り組みます。作業中または完了後に、Copilot のセッションを確認できます。提案された解決策のレビュー準備ができると、プルリクエストで通知されます。

## 範囲を明確にした指示の重要性

GitHub Copilot に魔法はありません。考える作業を省略できるわけではありません。一見簡単な操作でも、詳しく調べると複雑なことがあります。[Copilot cloud agent に依頼するタスクの範囲を慎重に定めてください][cloud-agent-best-practices]。AI ペアプログラマーとして、段階的に進め、学び、試し、状況に応じて調整します。生成 AI を導入しても、ソフトウェア開発の基本は変わりません。

## このリポジトリのカスタム指示

前のエクササイズでは、カスタム指示とその役割を学びました。すでにカスタム指示の実習を終えている場合は、`.github/copilot-instructions.md` が機能することを確認済みです。まだの場合は、このタイミングで簡単に確認してください。Copilot cloud agent に作業を依頼する前に、このリポジトリに含まれる指示ファイルを読み取り専用で確認すると、後でその影響を把握できます。

GitHub Web UI または起動済みの Codespace で、次のファイルを開きます。

- `.github/copilot-instructions.md` — **Code standards** セクション、特に TypeScript の規約と TSDoc のドキュメントコメントに関する要件を確認します。
- `.github/instructions/unit-tests.instructions.md` — `applyTo` frontmatter を確認します。この指示は `**/*.test.ts` に一致するファイルに適用されます。

次のセクションで **Code lacks documentation** issue を cloud agent に割り当てると、作成されたプルリクエストに TSDoc コメント、TypeScript の規約、コメントヘッダーが反映されているか確認できます。後のエクササイズで、PR のレビュー時に再度取り上げます。

## Copilot cloud agent の開発環境を設定する

コードの作成には、通常、開発環境の準備とセットアップスクリプトの実行が必要です。タスクを Copilot に割り当てる場合も同様です。Copilot はソフトウェアエンジニアのように作業します。

cloud agent は作業環境に [GitHub Actions][github-actions] を使います。`.github/workflows/copilot-setup-steps.yml` に設定した[セットアップワークフロー][setup-workflow]を作成すると、作業開始前に必要なツールや依存関係をインストールできます。ラボを進めやすくし、この機能を学べるよう、テンプレートにはあらかじめ設定が含まれています。Node.js、プロジェクトの依存関係、エンドツーエンドテスト用のブラウザーバイナリ、単一 Astro アプリ用にマイグレーションとシードを済ませた SQLite データベースを用意します。

```yaml
name: "Copilot Setup Steps"

# リポジトリの "Actions" タブからセットアップ手順をテストできます
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # *手順* に必要な最小限の権限を設定します。Copilot の操作には専用のトークンが付与されます。
    permissions:
      # 依存関係をインストールするなど、セットアップ手順でリポジトリをクローンする場合は `contents: read` 権限が必要です。ここでクローンしない場合は、手順の完了後に Copilot が自動的にクローンします。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # フロントエンド / アプリのセットアップ - Node.js (アプリ全体は Astro + Drizzle/libSQL です)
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

      # ビルドとテストに必要なデータを用意するため、ローカルの SQLite データベースをマイグレーションしてシードします。
      - name: Set up the database
        run: npm run db:setup
```

一般的な GitHub Actions ワークフローと同じ形式ですが、いくつか重要な点があります。

- `copilot-setup-steps` という 1 つのジョブがあり、Copilot がプルリクエストの作業を始める前に GitHub Actions で実行されます。
- `workflow_dispatch` トリガーが設定されています。リポジトリの **Actions** タブから手動で実行し、Copilot の作業開始を待たずにワークフローをテストできます。

## ドキュメントを追加する

ドキュメントの重要性は広く理解されていますが、古いままになっていたり、まったく存在しなかったりするプロジェクトは少なくありません。こうした技術的負債は放置されやすく、生産性を下げ、コードベースの保守や新しい開発者の参加を難しくします。Copilot はドキュメント作成にも役立つため、この issue を cloud agent に割り当てます。後のエクササイズで成果を確認します。

1. 新しいブラウザータブで github.com のリポジトリを開きます。
2. **Issues** タブを選択します。
3. **New issue** を選択して issue 作成画面を開きます。
4. **Blank issue** を選択します。
5. **Title** に `Code lacks documentation` と入力します。
6. **Description** に次のテキストを入力します。

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

7. **Create** を選択して issue を作成します。
8. 右側の **Assign to Copilot** を選択して割り当てダイアログを開きます。

   ![issue に Copilot を割り当てる画面](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

   ![Copilot の割り当ての詳細](../../../_images/ex4-assign-copilot-details.png)

10. **Pull Requests** タブを選択します。
11. 新しく作成されたプルリクエスト (PR) を開きます。タイトルは `[WIP]: Code lacks documentation` のようなものです。PR が表示されない場合は、少し待ってからブラウザーを更新してください。
12. 数分後、Copilot が todo リストを作成します。

> [!NOTE]
> Copilot の todo リストが PR に表示されるまで数分かかる場合があります。Copilot は環境を作成し (前述のワークフローを実行)、プロジェクトを分析して、解決方法を決めています。

13. リストを確認し、実行予定のタスクを確認します。
14. PR のタイムラインを下にスクロールし、Copilot が issue の作業を始めたことを示す更新を確認します。
15. **View session** ボタンを選択します。

   ![Copilot のセッション表示](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 更新された表示を確認するため、ページの再読み込みが必要な場合があります。

16. ライブセッションをスクロールし、Copilot がコードを調査して状態を把握し、計画を考え、コードを作成する様子を確認します。

この作業には数分かかる場合があります。Copilot cloud agent の主な利点は、非同期にタスクを実行して、ほかの作業に集中できることです。その機能を活用して、もう 1 つタスクを割り当て、アプリケーションへの機能追加も進めます。

## ゲーム詳細ページに関連ゲームを追加する

GitHub Copilot cloud agent を使うと、作業を分けて、別のタスクに集中している間にもう一方を処理できます。デザインチーム向けに関連ゲームを追加する作業が短時間で終わりそうでも、その時間をほかの作業に使えます。Copilot cloud agent に依頼しましょう。

1. github.com のリポジトリに戻ります。
2. **Issues** タブを選択します。
3. **New issue** を選択して issue 作成画面を開きます。
4. **Blank issue** を選択します。
5. **Title** に `Show related games on the game details page` と入力します。
6. **Description** に次の内容を入力します。

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

7. **Create** を選択して issue を作成します。
8. 右側の **Assign to Copilot** を選択します。
9. **Assign** を選択します。

まもなく、Copilot が作業を開始したことを示す 👀 が issue の最初のコメントに表示されます。

![Copilot が issue に取り組んでいることを目の絵文字で示す画面](../../../_images/ex4-issue-eyes-emoji.png)

Copilot は 2 つ目の依頼に取り組んでいます。Copilot cloud agent はソフトウェアエンジニアと同じように作業するため、常に監視する必要はありません。完了後にレビューできます。それでは、カスタムエージェントの作成と使用を見ていきましょう。

## まとめと次のステップ

[GitHub Copilot cloud agent][copilot-agents]について学びました。cloud agent に issue を割り当て、非同期で作業させることができます。技術的負債の解消、新機能の作成、フレームワーク間のコード移行などに活用できます。

このエクササイズでは、次の内容を学びました。

- コード生成環境のカスタマイズ。
- 操作が安全に行われるようにする方法。
- issue の範囲を明確に定める重要性。
- issue を Copilot に割り当てる方法。

cloud agent がバックグラウンドで作業している間に、カスタムエージェントの作成と使用に進みます。[カスタムエージェントについて][next-lesson]を確認してください。[Copilot cloud agent は MCP サーバー][cloud-agent-mcp]とカスタム指示も利用できます。これらは前のモジュールで扱いました。

## リソース

- [Copilot cloud agent について][copilot-agents]
- [GitHub issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent セットアップワークフローのベストプラクティス][cloud-agent-best-practices]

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
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent
