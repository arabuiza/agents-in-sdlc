---
slug: ja-jp/real-world-development/cloud
title: "GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

**[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent)** を使うと、GitHub Copilot にクラウド上の作業を非同期で任せられます。GitHub 上でタスクを割り当てると、cloud agent がバックグラウンドでリポジトリを調査して変更を加え、プルリクエストを作成します。その間、別の作業を進められます。

これらのエクササイズでは、cloud agent が従うカスタム指示を追加し、GitHub issue を割り当てて作業を依頼します。カスタムエージェントを確認して使い、作業方法を調整します。agents ダッシュボードからセッションを監視して方向を調整し、最後にプルリクエストをレビューして結果を改善します。

## エクササイズ

| エクササイズ | テーマ | 説明 |
|----------|-------------|-------------|
| [0. 前提条件][ex0] | セットアップ | リポジトリと Codespace を作成します |
| [1. カスタム指示][ex1] | コンテキスト | リポジトリのカスタム指示を追加し、cloud agent に反映します |
| [2. Copilot cloud agent][ex2] | 委任 | issue を cloud agent に割り当てます |
| [3. カスタムエージェント][ex3] | 専門エージェント | カスタムエージェントを作成してタスクを割り当てます |
| [4. エージェントの監視と管理][ex4] | 監視 | エージェントのセッションを監視して方向を調整します |
| [5. 反復とレビュー][ex5] | レビュー | Copilot の作業をレビューし、必要に応じて改善します |

## 前提条件

このワークショップへの参加前に、次のものを準備してください。

- [ ] 有効な **Copilot Student、Pro、Pro+、Business、Enterprise** プランを持つ GitHub アカウント
- [ ] GitHub Codespaces へのアクセス

> [!TIP]
> 有料プランを利用できない場合でも、認定を受けた学生は [GitHub Education][education] を通じて GitHub Copilot を無料で利用できます。**Copilot Student** プランには、このワークショップで使う agent、MCP、コードレビュー、Copilot CLI の機能が含まれているため、すべての実習を完了できます。

[education]: https://github.com/education/students

> [!NOTE]
> cloud agent は Copilot Free を除く **Copilot Student、Pro、Pro+、Business、Enterprise** プランで利用できます。Copilot Business または Enterprise では、管理者が組織で有効にする必要があります。

> [!NOTE]
> このコースでは MCP を扱いません。Copilot で MCP サーバーを使う方法については、[CLI ワークショップ](../cli/)または [VS Code ワークショップ](../vscode/)を参照してください。

## 開始する

**[エクササイズ 0: 前提条件から始める →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-custom-instructions/
[ex2]: 2-cloud-agent/
[ex3]: 3-custom-agents/
[ex4]: 4-managing-agents/
[ex5]: 5-iterating/
