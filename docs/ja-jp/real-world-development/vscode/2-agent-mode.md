---
title: "エクササイズ 2 - Copilot Agent Mode で機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

アプリケーションの簡単な更新でも、通常は複数のファイルを修正し、テストなどを実行する必要があります。開発者は、関連ファイルを探し、変更を加え、テストを実行し、問題を修正し、見落としたファイルを調べて、再度変更することになります。作業は続きます。

Copilot Agent Mode を使うと、IDE 内でより自律的に作業できます。開発者のように既存のプロジェクト構造を調べ、必要な変更を行い、テストなどを実行して、見つかった問題を自動的に修正します。Agent Mode を使ってサイトに機能を追加する方法を確認しましょう。

> [!NOTE]
> 名前は似ていますが、agent mode と cloud agent は用途が異なります。agent mode は IDE 内で動作し、すばやいフィードバックと対話を可能にします。cloud agent はチームメンバーのように非同期で作業し、issue とプルリクエストを通じてやり取りします。

このエクササイズでは、次の操作を学びます。

- Copilot Agent Mode がプロジェクトを調べ、関連ファイルを特定して、複数のファイルをまとめて変更する方法。
- GitHub Copilot Agent Mode で UI とデータレイヤーにわたる新機能を実装する方法。
- コードベースにマージする前に、Copilot Agent Mode が生成した変更とテストをレビューする方法。

## シナリオ

ゲームの一覧が増えてきたため、ユーザーがカテゴリとパブリッシャーで絞り込めるようにします。前のエクササイズで publishers ヘルパーを追加しました。今回は Copilot Agent Mode で、残りのデータレイヤー、UI、テストを完成させます。

## Tailspin Toys の Web サイトを実行する

変更を加える前に、現在の機能を確認します。

このサイトは開発者向けテーマのボードゲーム・クラウドファンディングプラットフォームで、ゲームの一覧と詳細を表示します。単一の Astro アプリで、ビルド時に静的 HTML としてページを生成します。ページは frontmatter から Drizzle ORM を介してローカルの SQLite データベースを直接参照します。別のバックエンド API やクライアント側 UI フレームワークはありません。再利用可能なデータアクセスヘルパーは `src/lib/` に置き、インタラクティブな動作には標準 DOM API を使った小さな Astro `<script>` を使います。

### Web サイトを起動する

サイトを簡単に実行できるよう、単一の Astro 開発サーバーを起動する `npm run dev` タスクが用意されています。

1. Codespace に戻ります。前のエクササイズの後なので、`main` にいるはずです。
2. Codespace 内で <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押して新しいターミナルを開きます。
3. `main` を更新してフィルタリング用ブランチを作成します。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 次のコマンドを実行して Web サイトを起動します。

   ```bash
   npm run dev
   ```

   Astro 開発サーバーが起動すると、次のような URL が表示されます。

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> `http://localhost:4321` を開くよう促すダイアログが表示された場合は、**x** を選択して閉じます。

5. ターミナルで <kbd>Command</kbd> (Mac) または <kbd>Ctrl</kbd> (Windows/Linux) を押しながら Astro サーバーのアドレス `http://localhost:4321` を選択し、サイトを開きます。

> [!NOTE]
> Codespace のターミナルで localhost の URL を選択すると、自動的に `https://<your-codespace-name>-4321.app.github.dev/` にリダイレクトされます。これは、Web サーバーを実行中の Codespace へのプライベートトンネルです。

### Web サイトを確認する

サイトが起動したら、機能を確認します。主なページは次のとおりです。

- **ホームページ:** ボードゲームのタイトル、画像、説明を一覧表示します。
- **ゲーム詳細ページ:** ゲームを選択すると、タイトル、説明、パブリッシャー、カテゴリなどの詳細を表示します。

## Copilot でバックログを確認する

> [!TIP]
> **Copilot Chat を開く**
>
> 次のエクササイズを始める前に、Codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選び、新しい会話を始めます。モードとモデルの選択はエクササイズによって異なります。必要な選択は各手順で説明します。

サイトの初期実装は動作しますが、さらに機能を追加します。テンプレートからプロジェクトを作成したときに自動登録されたバックログの issue を Copilot に表示してもらいましょう。

1. Chat ビューのエージェント選択メニューで **Agent** を選びます。Agent は自律的に計画し、複数ファイルを変更し、ターミナルコマンドを実行して、ツールを呼び出します。

   ![Chat ビューのエージェント選択メニューを示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

2. 利用可能なモデル一覧から **Claude Sonnet 4.5** を選びます。

> [!CAUTION]
> ワークショップの作成者が特定のモデルを推奨するものではありません。ワークショップ作成時に Claude Sonnet 4.5 を使用したため、手順に含めています。提案の一貫性を高めるためですが、LLM は確率的に動作するため、異なる提案が出る場合があります。これは正常な動作です。

> [!NOTE]
> LLM の確率的な性質により、Copilot が別の MCP コマンドを使う場合がありますが、タスクは完了できるはずです。

3. 次のプロンプトを送信し、バックログについて Copilot に尋ねます。

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. **Continue** を選択して、すべての issue を取得するコマンドを実行します。
5. 生成された issue の一覧を確認します。

Copilot は、ユーザーに最も役立つと考える順に issue を並べます。

## 指示ファイルを確認する

コード生成を開始する前に、作業のコンテキストを Copilot に渡す指示ファイルを確認します。この演習では、Web サイトの機能追加方法に関するコンテキストを含む [UI 指示ファイル](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md)を使います。

1. Codespace で `.github/instructions/ui.instructions.md` を開きます。
2. 機能追加に関する全体的なガイダンスを確認します。次の内容が含まれます。
   - アーキテクチャの概要。
   - コンポーネントの設計、テスト容易性、アクセシビリティの原則。
   - Astro、Tailwind CSS、Drizzle などのファイル種別に固有の指示へのリンク。

> [!TIP]
> 指示ファイルから、ほかの指示ファイルとプロジェクト内のファイルを参照できます。パスは指示ファイルの場所からの相対パスです。指示を再利用し、大きな指示を小さく分け、Copilot が参考にできる例を提示できます。

## フィルタリング機能を実装する

フィルタリングには、少なくとも次の 3 つの変更が必要です。

- データレイヤー (`src/lib/`) にフィルタリングのロジックを追加または調整します。
- フィルタリングの動作を確認するテストを追加または更新します。
- ゲーム一覧ページにフィルタリング UI を追加します。

コードベースにマージする前に、テストを実行して成功を確認する必要があります。Copilot Agent Mode にこれらのタスクを依頼します。

1. Copilot の現在の会話を続けるか、**New Chat** を選択して新しい会話を開始します。
2. **Add Context**、**Instructions**、**ui** の順に選択して UI 指示ファイルを追加します。

   ![UI 指示ファイルの選択例を示すスクリーンショット](../../../_images/ex3-select-instructions-file.png)

3. Chat ビューのエージェント選択メニューで **Agent** が選択されていることを確認します。

   ![Chat ビューのエージェント選択メニューを示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

4. モデルが **Claude Sonnet 4.5** であることを確認します。
5. バックログの関連 issue に基づいて機能を実装するよう、次のプロンプトを送信します。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Copilot がプロジェクトを調べ、機能に関連するファイルを見つける様子を確認します。データレイヤーのヘルパー、UI、テストを探した後、ファイルを変更してテストを実行します。

   ![Copilot がプロジェクトファイルを調査する画面](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot はプロジェクトの調査、ファイルの変更、テストの実行などを行います。タスクやコードベースの複雑さによって、数分かかることがあります。作業中にエディターに **Keep** と **Undo** が表示される場合があります。作業中に選択する必要はありません。完了後にすべての変更を保持または取り消せます。

7. Copilot のプロンプトに従い、**Continue** を選択してテストを実行します。

   ![Copilot Chat ペインにテスト実行の確認ダイアログが表示された画面](../../../_images/ex3-agent-mode-run-tests.png)

8. 作業中に一時停止したり、テストが失敗したりする場合があります。Copilot はエラーを検出しなくなるまでコード生成とテストを繰り返します。

   ![Copilot Agent Mode の完了したチャットセッション](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 生成されたコードに問題がないか確認します。

> [!CAUTION]
> Copilot などの AI ツールが生成したコードは、必ずレビューしてください。

10. Web サイトを開いているブラウザーに戻り、新しい機能を確認します。
11. 動作とコードを確認したら、Copilot Chat ウィンドウで **Keep** を選択します。

## まとめと次のステップ

GitHub Copilot Agent Mode を使って、Tailspin Toys に機能を追加する方法を学びました。

- Copilot Agent Mode は UI とデータレイヤーにわたって機能を実装できます。
- プロジェクトを調査し、関連ファイルを見つけて、複数ファイルをまとめて変更できます。
- コードベースにマージする前に、生成された変更とテストをレビューできます。

次は [Playwright MCP サーバーで機能をテストし][next-lesson]、プルリクエストを作成します。

### おまけの実習 — ページネーションを実装する

ゲームの一覧が増えると、ページネーションが必要になります。このエクササイズで学んだことを使い、Copilot にページネーションの追加を依頼します。次の点を検討してください。

- 既存の指示ファイルを使うなど、現在のベストプラクティスに従います。
- ページサイズをユーザーが選べるようにするか、固定にするかを決めます。
- 希望する実装に必要なガイダンスをプロンプトに含めます。
- Copilot に変更やコンテキストを伝え、反復が必要になる場合があります。Copilot と作業する場合の通常の進め方です。

## リソース

- [Copilot の ask、edit、agent mode: それぞれの役割と使い分け][choose-mode]
- [VS Code の agent mode][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
