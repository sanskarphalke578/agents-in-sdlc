---
slug: ja-jp/real-world-development/app
title: "GitHub Copilot app"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

**[GitHub Copilot app](https://docs.github.com/copilot/concepts/agents/github-copilot-app)** は、Copilot CLI を基盤とするデスクトップ アプリケーションです。エージェント主導の開発に必要な機能を、一つの専用ワークスペースにまとめています。複数のエージェント セッションを並行して実行し、セッション モードを切り替え、共有 Canvas を使い、GitHub Issue とプルリクエストを直接管理できます。また、リベース、レビュー フィードバック、継続的インテグレーション (CI) の修正、マージまでプルリクエストを導く **Agent Merge** も利用できます。

このワークショップでは、Tailspin Toys の一連の開発ワークフローに取り組みます。

1. プロジェクトを準備し、アプリをインストールしてリポジトリを接続し、ワークスペースと用意されたバックログを確認します。
2. 星評価を小さく変更し、ブラウザーで結果を確認して、最初のプルリクエスト (PR) を手動でマージします。
3. フィルタリング Issue から開始し、**Plan** モードで方針を定め、**Autopilot** モードで実装して、**Interactive** モードでレビューします。
4. リポジトリの命令を更新し、フィルタリング作業に適用します。
5. 既存の `quality-checks` スキルをカスタマイズし、プロジェクトのチェックに使います。
6. Playwright Model Context Protocol (MCP) サーバーを追加し、ブラウザーでフィルタリング機能を確認します。
7. 品質保証 (QA) カスタム エージェントを作成し、要件、カバレッジ、検証の根拠をレビューします。
8. フィルタリングの変更全体をレビューし、2 つ目の PR に Agent Merge を使います。
9. Canvas の利用可否を確認してから、Database Explorer を使い、リポジトリに保存するトリアージ Canvas を作成してテストします。必要な機能を利用できない場合は、ブロッカーを記録して読み取り専用の代替方法を使うか、まとめのレッスンに進みます。

ワークショップでは、星評価と、命令の更新、スキルの更新、QA プロファイル、テストを含むフィルタリング機能の 2 つの PR を作成します。どちらも更新済みの `main` から始めます。フィルタリングと品質確認のワークフローは、1 つのセッション、worktree、ブランチを共有し、各ツールを学ぶ間も作業を続けます。最後の Canvas 演習も同じセッションで行い、PR ワークフローを繰り返さずに共有サーフェスの作成とテストに集中します。

## レッスン

| レッスン | トピック | 説明 |
|--------|-------|-------------|
| [0. 前提条件][ex0] | セットアップ | Node.js をインストールし、Tailspin Toys プロジェクトのコピーを作成する |
| [1. Copilot app のインストール][ex1] | セットアップ | アプリをインストールしてプロジェクトを接続し、ワークスペースを確認する |
| [2. 星評価を追加する: 手軽な改善][ex2] | 最初の変更 | 既存の評価と未評価時の表示を追加し、PR 1 をマージする |
| [3. エージェント モード: Plan と Autopilot][ex3] | エージェント モード | Issue から機能を計画し、Autopilot で実装して Interactive モードでレビューする |
| [4. カスタム命令で Copilot を導く][ex4] | コンテキスト | 命令を確認して更新し、フィルタリング機能に適用する |
| [5. quality-checks スキルをカスタマイズして使う][ex5] | 繰り返し実行できるチェック | 既存のスキルを確認し、レポート形式を変更して実行する |
| [6. Playwright MCP で機能を検証する][ex6] | ブラウザーでの確認 | Customize から MCP を設定し、フィルタリングの動作を確認する |
| [7. QA エージェントを作成して使う][ex7] | 要件とカバレッジ | 専門家プロファイルを作成して選び、最後の検証情報を集める |
| [8. 機能 PR を作成してマージする][ex8] | レビューとマージ | フィルタリング、命令、スキル、QA プロファイル、テストをレビューし、2 つ目の PR に Agent Merge を使う |
| [9. Canvas を確認して作成する][ex9] | コラボレーション | Database Explorer を使い、リポジトリに保存するトリアージ Canvas を作成してテストする |
| [10. まとめと次のステップ][ex10] | まとめ | ワークフロー、成果物、追加リソースを振り返る |

## 前提条件

このワークショップに参加する前に、次のものを用意してください。

- [ ] **Copilot Student、Pro、Pro+、Business、Enterprise** のいずれかが有効な GitHub アカウント
- [ ] **macOS、Linux、Windows** のいずれかを実行するコンピューター
- [ ] コンピューターに[インストールされた Git][install-git]

> [!TIP]
> 有料プランを利用していない場合、認証済みの学生は [GitHub Education][callout-student-plan-education] を通じて GitHub Copilot を無料で利用できます。**Copilot Student** プランには、このワークショップで使う agent、MCP、コードレビュー、Copilot CLI の機能が含まれているため、すべてのハーネスを完了できます。

> [!NOTE]
> Copilot app は Codespace ではなく自分のコンピューターで動作します。そのため、[前提条件のレッスン][ex0]では、アプリのインストール前に Node.js をインストールし、プロジェクトのコピーを作成します。

> [!NOTE]
> Copilot Business または Copilot Enterprise を利用している場合、アプリを使うには管理者が **GitHub Copilot app** ポリシーを有効にしておく必要があります。これは Copilot CLI ポリシーとは別です。

## はじめる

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
