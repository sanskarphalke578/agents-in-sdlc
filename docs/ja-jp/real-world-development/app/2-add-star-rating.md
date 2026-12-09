---
title: "レッスン 2 - 星評価を追加する: 手軽な改善"
description: "GitHub Copilot app で最初のエージェント セッションを開始し、ゲーム カードに小さな変更を加えて、最初のプルリクエストとしてマージします。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

前のレッスンでは、ワークスペースを確認してクイックチャットを使いました。次は**エージェント セッション**を開始し、プロジェクトに最初の変更を加えます。小さな変更から始めましょう。ゲームのデータには星評価がありますが、ホーム ページのゲーム カードにはまだ表示されていません。エージェントに評価を表示させ、変更をレビューして、最初のプルリクエストとしてマージします。

このレッスンでは、次の操作を行います。

- エージェント セッションを開始し、セッションの構成を確認します。
- エージェントにプロジェクトの小さな変更を依頼します。
- ワークスペースの差分ビューで変更をレビューします。
- アプリをローカルで実行し、ブラウザーで変更を確認します。
- 最初のプルリクエストを作成してマージします。

## シナリオ

Tailspin Toys の各ゲームには星評価があり、ゲーム詳細ページにはすでに表示されています。一方、ホーム ページのゲーム カードには、タイトル、カテゴリ、パブリッシャー、説明しか表示されていません。最初のセッションのウォームアップとして、各カードに既存の評価を表示します。最初のセッションに適した、小規模で独立した変更です。

## セッションの構造

**セッション**は、独立した専用ワークスペースで動くエージェントとの会話です。各セッションに専用の **Git worktree とブランチ**が割り当てられます。そのため、あるセッションで機能を追加しながら、別のセッションでバグを修正するなど、変更を競合させずに複数の作業を同時に進められます。セッションはリポジトリごとにまとめられてサイドバーに表示され、選択して切り替えます。

セッションには、エージェントとの**会話**、エージェントがファイルを調べて編集する**ツール アクティビティ**、差分を確認できる**変更ファイル**の一覧が表示されます。

## セッションを開始して変更を依頼する

プロジェクトの調査と機能実装を始めるため、新しいセッションを開始します。[アプリのセットアップ][prior-lesson]で、GitHub リポジトリからプロジェクトを追加しました。そのリポジトリに新しいセッションを作成して変更を依頼します。

1. GitHub Copilot app に戻ります。閉じている場合は開きます。
2. サイドバー上部の **+** を選択して、新しいセッションを開始します。
3. リポジトリとして `tailspin-toys` を選択します。
4. プロンプト ボックスの下で **new working tree** と **Interactive** モードを選び、次のプロンプトを送信します。

    ```plaintext
    Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
    ```

5. <kbd>Enter</kbd> を押して、プロンプトを Copilot に送信します。

Copilot app は最初にプロジェクトを分離したコピーである新しい worktree を作成し、作業を開始します。その後、プロジェクトを調べて機能追加に必要なファイルを探し、コードを作成します。Copilot app を使って新機能を追加できました。

## 差分をレビューする

小さな変更でも、マージする前に AI が生成した変更をレビューしてください。Copilot app で内容を確認します。

1. アプリの右上にある **Toggle review panel** を選択します。パネルが開いたら **Changes** を選択し、変更ファイルとその差分を確認します。

    ![Create PR の右側に Toggle review panel ボタンがある GitHub Copilot app の上部ツールバー](../../../_images/app-2-review-panel.png)

2. ゲーム詳細の表示に使う中心的なファイル `GameCard.astro` にコードが追加されていることを確認します。評価があれば表示し、`starRating` が `null` であれば "No rating yet" と表示する次のようなコードが追加されます。

   ```astro
   {game.starRating !== null ? (
       <span class="text-xs font-medium px-2.5 py-0.5 rounded bg-amber-900/60 text-amber-300" data-testid="game-rating">
           ★ {game.starRating} / 5
       </span>
   ) : (
       <span class="text-xs font-medium text-slate-500" data-testid="game-rating-empty">
           No rating yet
       </span>
   )}
   ```

> [!NOTE]
> Copilot を含む生成 AI ツールは確率的に動作するため、生成コードは例と異なる場合があります。ただし、比較的似たコードになるはずです。

## 変更を確認する

ブラウザーを開く前に、エージェントの自動チェック結果をレビューします。数値の `starRating` と、`null` の場合の代替表示の両方をテストしていることを確認してください。前提条件が不足していたり、チェックがスキップされたりしている場合は成功ではありません。インストールの要求は、承認前に内容を確認します。

コードを読むだけで動作すると判断するのではなく、Copilot に Web サイトを開いてもらい、更新した UI を確認します。Web サイトを起動し、ブラウザー Canvas で開くよう依頼します。

> [!TIP]
> Canvas は Copilot app 内で使えるインタラクティブなウィジェットです。後のレッスンではカスタム Canvas を調べて自分でも作成しますが、ここでは組み込みのブラウザー Canvas を使います。

1. 次のプロンプトを使い、アプリを起動してブラウザー Canvas でページを開くよう Copilot に依頼します。

    ```plaintext
    Start the app and open it in the browser canvas.
    ```

2. 数分以内にアプリが起動し、Copilot app 内にブラウザー ウィンドウが開きます。
3. 評価済みのゲーム カードに 5 段階評価が表示されることを確認します。
4. 確認が終わったら、次のプロンプトを使い、このセッションで起動した開発サーバーを停止するよう Copilot に依頼します。

    ```plaintext
    Stop the dev server and close the browser canvas.
    ```

## 最初のプルリクエストを作成してマージする

機能を作成できました。次は、コードベースに新しいコードをマージするプルリクエスト (PR) を作成します。

1. 右上隅の **Create PR** を選択します。
2. 認証を求められた場合は **Sign in with your browser** を選択し、画面の案内に従います。
3. リポジトリのポリシーにより、PR を作成する前に関連する Issue が必要だと Copilot が説明した場合は、その手順に従うよう確認します。
4. Copilot が PR を作成します。
5. チャットのすぐ上にある **PR** バブルを選択し、レビュー パネルで PR を開きます。ここで PR をレビューできます。
6. 準備ができたら **Ready to merge** を選択します。
7. 表示されたダイアログで **Merge pull request** を選択し、PR をマージします。

## まとめと次のステップ

GitHub Copilot app を使って、最初の変更をリリースできました。具体的には、次の操作を行いました。

- エージェント セッションを開始し、セッションの構成を学びました。
- ゲーム カードに小さく対象を絞った変更を加えるようエージェントに依頼しました。
- ワークスペースの差分ビューで変更をレビューしました。
- アプリをローカルで実行し、ブラウザーで星評価を確認しました。
- PR 1 を作成してチェックをレビューし、明示的にマージしました。

次は、[フィルタリング Issue から始め、Plan と Autopilot モードを使って][next-lesson]、より大きな機能を実装します。

## リソース

- [GitHub Copilot app でエージェント セッションを操作する][agent-sessions]
- [GitHub Copilot app について][about-copilot-app]
- [GitHub Copilot app で Issue とプルリクエストを管理する][managing-issues-prs]

[prior-lesson]: ../1-install-copilot-app/
[next-lesson]: ../3-agent-modes/
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
