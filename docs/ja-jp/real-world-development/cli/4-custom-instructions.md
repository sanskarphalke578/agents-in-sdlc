---
title: "レッスン 4 - カスタム命令で Copilot を導く"
description: "リポジトリの命令を確認し、ドキュメント標準を追加してフィルタリング機能に適用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

生成 AI を使うときは、コンテキストが重要です。タスクを特定の方法で進める必要がある場合は、そのガイダンスを Copilot が参照できるようにします。[命令ファイル][instruction-files]では、必要なコードだけでなく、その構成方法も指定できます。フィルタリング機能を実装したので、Copilot が参照した命令を確認し、ドキュメント標準を追加してコードに適用します。

このレッスンでは、次の操作を行います。

- リポジトリの命令ファイルとパスに応じた命令ファイルがエージェントに適用される仕組みを確認します。
- コーディング標準を徹底するため、命令ファイルを更新します。
- 命令ファイルがコードに与える影響を確認します。

## シナリオ

Tailspin Toys には、開発手法に関するガイドラインと要件があります。

- コメントでは、コードの内容を繰り返さず、意図と自明でない決定事項を説明します。
- `db/` と `src/lib/` で公開される関数には、目的、パラメーター、戻り値を TSDoc/JSDoc で記述します。該当する場合は、注入可能な `db` 引数も説明します。
- 再利用可能な Astro コンポーネントでは `Props` の契約を文書化し、関連コードが変更されたらコメントも最新の状態にします。
- 既存のフォーマットと lint のガイダンスを維持します。

命令ファイルを使い、Copilot が開発方針に沿ってタスクを進められるようにします。

## 命令ファイル

カスタム命令を使うと、コーディング スタイルや要件を Copilot に伝え、より適切な提案やコード スニペットを得られます。好みの規約、ライブラリ、コードに含めたいコメントを指定できます。リポジトリ全体に適用する命令と、特定のファイル形式やタスクに適用する命令を作成できます。

命令ファイルには次の 2 種類があります。

- `.github/copilot-instructions.md` は、リポジトリ内のすべてのリクエストで Copilot に送られる単一の命令ファイルです。ほとんどのリクエストに関係するプロジェクト レベルの情報を記載します。
- `.github/instructions/*.instructions.md` は、特定の言語、ファイル形式、タスクに関するガイドラインを記載します。

> [!NOTE]
> 他の命令形式への対応状況は環境によって異なります。特定の形式を使用する前に、[カスタム命令の対応状況][custom-instructions-support]を確認してください。

## このプロジェクトのカスタム命令ファイルを確認する

スターター プロジェクトには、すでに命令ファイルが用意されています。変更前に内容を確認し、変更後の影響と比較します。

1. Codespace に戻ります。
2. Codespaces エディターで (ターミナルではなく) `.github/copilot-instructions.md` を開きます。
3. プロジェクトの概要とコーディング ガイダンスを確認します。この命令は、リポジトリ内で Copilot とやり取りするすべての場面に適用されます。
4. `.github/instructions` フォルダーを開き、ファイルを確認します。Astro ファイル、Drizzle データ レイヤー、テストなどの命令があります。
5. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` フィールドを確認します。このフィールドの glob に一致したファイルに命令が適用されます。
6. `.github/instructions/drizzle.instructions.md` を開き、他の命令ファイルや既存のプロジェクト ファイルへのリンクを確認します。複雑な命令を小さな再利用可能ファイルに分け、Copilot が参照する例を示せます。

## チームの方針に合わせて命令ファイルを更新する

すでに用意された命令ファイルは有用ですが、TSDoc コメントを追加する標準が不足しています。中核となる `copilot-instructions.md` を変更します。

1. `.github/copilot-instructions.md` の 35 行目付近にある **Code formatting guidance** セクションを見つけます。
2. 最後の箇条書きとして、次の行を追加します。

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

変更は自動的に保存されます。

## 更新したガイダンスを適用する

Copilot CLI は会話開始時にリポジトリの命令を読み込みます。フィルタリングのコンテキストを保ったまま新しいガイダンスを適用するため、会話を終了して再開します。

1. フィルタリングの会話が開いている場合は、`/exit` を入力して閉じます。Copilot CLI は会話を自動保存します。
2. `game-filters-cli` ブランチのリポジトリ ルートから、保存済みの会話を再開します。

   ```bash
   copilot --resume
   ```

   選択画面が表示されたら、フィルタリングの会話を選び、`game-filters-cli` ブランチがチェックアウトされていることを確認します。
3. Copilot にガイダンスを適用するよう依頼します。

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. `/diff` を入力して、変更された TypeScript ファイルを確認します。新しい TSDoc コメントが追加され、コードを正確に説明していることを確認します。

## まとめと次のステップ

このプロジェクトで Copilot が命令ファイルを使う仕組みを確認し、新しい標準を機能に適用しました。具体的には、次の操作を行いました。

- リポジトリの命令とパスに応じた命令ファイルの役割を確認しました。
- 命令ファイルを更新して、コーディング標準を徹底しました。
- 命令ファイルがコードに与える影響を確認しました。

次は、[再利用可能な quality-checks スキルをカスタマイズして実行し][next-lesson]、lint とテストを一貫して実行します。

## リソース

- [Copilot CLI にカスタム命令を追加する][instruction-files]
- [カスタム命令の対応状況][custom-instructions-support]
- [カスタム命令を作成するためのベスト プラクティス][instructions-best-practices]
- [Awesome Copilot — 命令ファイルなどのリソース集][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
