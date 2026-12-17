---
title: "演習 2 - Copilot Agent Mode で機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

小さなアプリケーションの変更でも、通常は複数ファイルを更新し、テストを実行する必要があります。開発者は関連ファイルを探して変更し、テストを実行し、問題を調査して、見落としたファイルを再度直す作業を繰り返します。

Copilot Agent Mode は、IDE 内でより自律的に作業するための機能です。既存のプロジェクト構成を調べ、必要なファイルを更新し、テストなどのタスクを実行し、見つかった問題を自動的に修正します。Agent Mode を使って、Web サイトに機能を追加する方法を確認しましょう。

> [!NOTE]
> 名前は似ていますが、agent mode と cloud agent は異なる用途向けです。Agent mode は IDE 内で動作し、すばやいフィードバックと対話を可能にします。Cloud agent は Issue とプル リクエストを通じてやり取りし、チーム メンバーのように非同期で作業します。

この演習では、Copilot Agent Mode がプロジェクトを調べて関連ファイルを特定する方法、UI とデータ レイヤーにわたって機能を実装する方法、生成された変更とテストをレビューしてからマージする方法を学びます。

## シナリオ

ゲームの一覧が増えているため、利用者がカテゴリーと発行元で絞り込めるようにします。前の演習で発行元ヘルパーを追加しました。残りのデータ レイヤー、UI、テストを Copilot Agent Mode で仕上げます。

## Tailspin Toys の Web サイトを実行する

変更を加える前に、Tailspin Toys の現在の機能を確認します。これはボード ゲームのクラウドファンディング サイトです。単一の Astro アプリがビルド時に静的 HTML を生成します。ページは frontmatter 内から Drizzle ORM を使ってローカルの SQLite データベースを直接問い合わせます。別のバックエンド API やクライアント側 UI フレームワークはありません。再利用可能なデータ アクセス ヘルパーは `src/lib/` にあり、インタラクティブ機能には標準 DOM API を使う小さな Astro `<script>` を使います。

### Web サイトを起動する

`npm run dev` タスクで単一の Astro 開発サーバーを起動できます。

1. Codespace に戻ります。前の演習の続きで `main` にいることを確認します。
2. Codespace のターミナルで <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押して新しいターミナルを開きます。
3. フィルタリング用ブランチを作成します。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 次のコマンドでサイトを起動します。

   ```bash
   npm run dev
   ```

   Astro の開発サーバーが起動すると、次のような URL が表示されます。

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> `http://localhost:4321` を開くダイアログが表示された場合は、**x** を選択して閉じます。

5. ターミナルに表示された `http://localhost:4321` を、<kbd>Command</kbd> (Mac) または <kbd>Ctrl</kbd> (Windows/Linux) を押しながら選択して Web サイトを開きます。

> [!NOTE]
> Codespace のターミナルで localhost の URL を選ぶと、`https://<your-codespace-name>-4321.app.github.dev/` に転送されます。これは Codespace 上の Web サーバーへのプライベート トンネルです。

### Web サイトを確認する

Web サイトには、ゲームのタイトル、画像、説明を表示するホームページと、タイトル、説明、発行元、カテゴリーなどの情報を表示するゲーム詳細ページがあります。

## Copilot でバックログを確認する

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に Codespace に戻り、Copilot Chat パネルを開き、**新しいチャット**を選択して新しい会話を始めます。モードとモデルの選択は演習ごとに異なります。必要な場合は各手順で説明します。

テンプレートからプロジェクトを作成すると、Issue のバックログも自動的に用意されます。Copilot に確認を依頼します。

1. Chat ビューのエージェント一覧から **Agent** を選びます。Agent は複数ファイルの変更を計画・実装し、ターミナル コマンドとツールを実行できます。

   ![Chat ビューでエージェントを選択する画面](../../../_images/shared-chat-mode-selector.png)

2. 利用可能なモデル一覧から **Claude Sonnet 4.5** を選択します。

> [!CAUTION]
> このモデルを特別に推奨する意図はありません。ワークショップの作成に Claude Sonnet 4.5 を使用したため、手順に含めています。コードの提案が比較的一貫することを期待していますが、LLM は確率的に動作するため、手順と異なる提案が生成されるのは正常です。

> [!NOTE]
> LLM の確率的な性質により、Copilot は別の MCP コマンドを使う場合がありますが、タスクを完了できるはずです。

3. 次のプロンプトを送信し、GitHub リポジトリのバックログを確認します。

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. すべての Issue を一覧表示するコマンドを実行するため **Continue** を選択します。
5. Copilot が生成した Issue の一覧と優先順位を確認します。

## 指示ファイルを確認する

コード生成を開始する前に、Copilot にコンテキストを与える `.github/instructions/ui.instructions.md` を確認します。ここには Web サイトの機能追加に関する指針があります。

1. Codespace で `.github/instructions/ui.instructions.md` を開きます。
2. アーキテクチャの概要、コンポーネント設計・テスト容易性・アクセシビリティの原則、Astro、Tailwind CSS、Drizzle などの指示ファイルへのリンクを確認します。

> [!TIP]
> 指示ファイルから、ほかの指示ファイルやプロジェクト内ファイルを参照できます。パスは指示ファイルからの相対パスです。指示を再利用し、大きなセットを小さく分け、Copilot が参照する例を示せます。

## フィルタリング機能を実装する

フィルタリングには、データ レイヤー (`src/lib/`) のロジック、動作を確かめるテスト、ゲーム一覧ページの UI が必要です。マージ前にテストを実行して成功させます。Copilot Agent Mode に依頼しましょう。

1. 現在の会話を続けるか、**New Chat** で新しい会話を始めます。
2. **Add Context**、**Instructions**、**ui** の順に選んで指示ファイルを追加します。

   ![UI 指示ファイルを選択する画面](../../../_images/ex3-select-instructions-file.png)

3. Chat ビューのエージェント一覧で **Agent** が選択されていることを確認します。

   ![Chat ビューでエージェントを選択する画面](../../../_images/shared-chat-mode-selector.png)

4. モデルが **Claude Sonnet 4.5** であることを確認します。
5. バックログの Issue に基づいて機能を実装するよう、次のプロンプトを送信します。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Copilot がプロジェクトを調べ、データ レイヤー、UI、テストに関連するファイルを見つけて変更し、テストを実行する様子を確認します。

   ![Copilot がプロジェクトのファイルを調べる画面](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot はプロジェクトの調査、ファイルの変更、テスト実行などを行います。タスクやコードベースによって数分かかることがあります。作業中、エディターに **Keep** と **Undo** が表示される場合があります。完了するとすべての変更に対応する操作が表示されるため、作業中に選択する必要はありません。

7. Copilot に求められたら **Continue** を選び、テストを実行します。

   ![Copilot Chat でテスト実行の確認を求める画面](../../../_images/ex3-agent-mode-run-tests.png)

8. 作業中に一時停止したりテストが失敗したりしても問題ありません。Copilot はエラーがなくなるまでコード生成とテストを反復します。

   ![Copilot Agent Mode のチャット セッションが完了した画面](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 生成されたコードに問題がないか確認します。

> [!CAUTION]
> Copilot などの AI ツールが生成したコードは、必ずレビューしてください。

10. Web サイトが開いているブラウザーに戻り、新しい機能を試します。
11. 動作とコードを確認したら、Copilot Chat ウィンドウで **Keep** を選びます。

## まとめと次のステップ

Copilot Agent Mode を使って Tailspin Toys に機能を追加し、プロジェクトの調査、関連ファイルの特定、UI とデータ レイヤーにわたる実装、テストと変更のレビューを行いました。

次は[Playwright MCP サーバーで機能をテストし][next-lesson]、プル リクエストを作成します。

### ボーナス演習 — ページネーションを実装する

ゲーム一覧が増えるとページネーションが必要になります。この演習の学びを使って、Copilot にページネーションを追加するよう依頼します。既存の指示に従うこと、ページ サイズを利用者が選ぶか固定するかなどの動作を決めること、必要なガイダンスをプロンプトに含めることを検討してください。Copilot と反復して変更やコンテキストを依頼するのは通常の作業方法です。

## リソース

- [Copilot の ask、edit、agent mode: それぞれの違いと使い分け][choose-mode]
- [VS Code の agent mode][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
