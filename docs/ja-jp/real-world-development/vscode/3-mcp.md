---
title: "演習 3 - Playwright MCP サーバーで機能をテストする"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: Agent mode][previous-lesson] · [次のレッスン: カスタム エージェント →][next-lesson]

agent mode でフィルタリング機能を作成しました。プル リクエストを開く前に、ブラウザーで実際に動作することを確認します。自分でアプリを操作する代わりに **Playwright MCP サーバー**を接続し、Copilot に実際のブラウザーを操作させて機能をテストします。その後、ブランチを公開して PR を作成します。

この演習では、Model Context Protocol (MCP) と MCP サーバーが Copilot にツールを追加する仕組みを学び、Playwright MCP サーバーをワークスペースに追加し、フィルタリング機能の手動テストを Copilot に依頼して、ブランチを公開し PR を作成します。

## Model Context Protocol (MCP) とは

agent mode は、エディターの外部にあるツールを使えると、さらに便利になります。Model Context Protocol (MCP) は Copilot が外部のツールやサービスと通信するための標準的な方法です。

![agent mode の内部構成と、コンテキスト、LLM、MCP サーバーや VS Code 拡張機能が提供するツールとの連携を示す図](../../../_images/ex1-mcp-diagram.png)

[Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) を使うと、AI エージェントが外部のツールやサービスと通信できます。リソースを使って最新情報にアクセスしたり、ツールを使ってユーザーに代わって操作したりできます。

ツールやリソースは、エージェントと外部サービスをつなぐ MCP サーバー経由で利用します。MCP サーバーは既存 API や NPM パッケージなどのローカル ツールとの通信を管理し、エージェントが利用できるツールやリソースを提供します。

- **[GitHub MCP Server](https://github.com/github/github-mcp-server)**: GitHub リポジトリを管理する API を提供し、リポジトリの作成、更新、Issue やプル リクエストの管理などを可能にします。
- **[Playwright MCP Server](https://github.com/microsoft/playwright-mcp)**: Playwright のブラウザー自動化機能を提供し、Web ページの移動、フォームの入力、ボタン選択などを可能にします。

さまざまなツールやリソースを利用できる MCP サーバーがあります。GitHub は、エコシステム内の MCP サーバーを見つけたり貢献したりしやすくするため、[MCP レジストリ](https://github.com/mcp)をホストしています。

> [!CAUTION]
> セキュリティの観点から、MCP サーバーもほかの依存関係と同様に扱ってください。利用前にソース コードを慎重に確認し、発行元を検証して、セキュリティへの影響を検討します。信頼できる MCP サーバーだけを使い、機密リソースや操作へのアクセスを許可する際は注意してください。

## MCP の構成を確認する

`.vscode/mcp.json` ファイルで、この VS Code ワークスペースから利用できる MCP サーバーを設定します。

1. Codespace で `.vscode/mcp.json` を開きます。
2. `github` サーバーが設定済みであることを確認します。

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        }
      }
    }
    ```

この `github` エントリはプロジェクト テンプレートに含まれているため、前の演習で Copilot はバックログの Issue を読み取れました。[リモート GitHub MCP サーバー][remote-github-mcp-server]を使うため、ローカルにインストールする必要はありません。VS Code は HTTP 経由で接続し、Copilot が初めてツールを利用するときに GitHub で認証します。

## Playwright MCP サーバーを追加する

次は 2 つ目のサーバーを追加します。[Playwright MCP サーバー][playwright-mcp-server]は Copilot が操作できるブラウザーを提供します。

1. `.vscode/mcp.json` の `github` と並べて `playwright` エントリを追加し、次のようにします。

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        },
        "playwright": {
          "command": "npx",
          "args": ["@playwright/mcp@latest", "--headless"]
        }
      }
    }
    ```

2. ファイルを保存します。

リモートの `github` サーバーと異なり、`playwright` はローカル サーバーです。VS Code が `npx @playwright/mcp@latest` を実行して起動します。`--headless` は画面を表示せずにブラウザーを実行するオプションです。Codespace には表示用デスクトップがないため必要です。

> [!NOTE]
> Tailspin Toys ではエンドツーエンド テストに Playwright を使うため、必要なブラウザーはすでにインストールされていることが多いです。ブラウザーが見つからないと Copilot が報告した場合は、`npx playwright install chromium` を実行して、もう一度試します。

## サーバーを起動して信頼する

VS Code は必要に応じて MCP サーバーを起動します。Copilot が初めてサーバーのツールを必要としたときにサーバーが開始され、信頼するか確認を求められます。

1. `.vscode/mcp.json` の `playwright` エントリの上に表示される **Start** 操作を選択し、設定が正しいことを確認します。
2. サーバーを信頼するよう求められた場合は、設定を確認し、サーバーを起動するため信頼することを選択します。

手動での起動は省略できます。その場合は、次の手順で Copilot がツールを必要としたときに VS Code が起動し、信頼の確認を求めます。

## フィルタリング機能をテストする

[Playwright MCP サーバー][playwright-mcp-server]に接続すると、Copilot がブラウザーを操作できます。ページを開き、移動し、フィルターを適用して結果を読み取るため、自分でアプリを操作せずに機能を確認できます。ブラウザーで見た内容を要約してもらい、会話を続けながら素早く検証できます。

Playwright MCP サーバーは、スクリーンショットではなくページの[アクセシビリティ ツリー][playwright-mcp-server]を使います。ボタン、リンク、リスト項目などのラベル付き要素をエージェントが扱うため、簡単な機能確認がアクセシビリティの基本確認にもなります。

MCP サーバーに接続し、アプリが起動している状態で、次のプロンプトを Copilot に送ります。

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot は Playwright MCP サーバー経由でブラウザーを起動し、各手順を実行して結果を報告します。Issue の受け入れ条件に照らし合わせて報告を確認します。問題があれば、PR を作成する前に質問を続けるか、コードを修正するよう依頼します。

> [!NOTE]
> テストするには、アプリが `http://localhost:4321` で実行されている必要があります。開発サーバーを停止した場合は、プロンプトを送る前に再起動します。Copilot が Playwright MCP サーバーを初めて使うときにブラウザーのダウンロードが必要になる場合があります。見つからないと報告された場合は `npx playwright install chromium` を実行して、もう一度試します。

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## ブランチを公開してプル リクエストを作成する

機能の動作を確認したので、チームでレビューするために PR を作成します。まず `filtering-vscode` ブランチを公開します。

1. Codespace の **Source Control** パネルに移動し、Copilot が行った変更を確認します。
2. **+** アイコンを選んで変更をステージします。
3. **Sparkle** ボタンでコミット メッセージを生成します。

   ![変更を表示する Source Control パネル](../../../_images/ex3-source-control-changes.png)

4. **Publish** を選択してブランチをリポジトリにプッシュします。

## プル リクエストを作成する

github.com や GitHub コマンド ライン インターフェイス (CLI) などで PR を作成できます。GitHub Copilot を使って、関連する Issue を見つけ、関連付けた PR を作成しましょう。

1. Copilot Chat パネルに移動し、**New Chat** で新しいセッションを開始します。
2. GitHub ツールを使えるよう、エージェント一覧で **Agent** が選択されていることを確認します。
3. 次のように Copilot に PR の作成を依頼します。

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. Copilot が情報取得や操作を行う際に **Continue** を選びます。GitHub ツールを初めて使うときに GitHub 認証を求められた場合は、表示される手順に従います。
5. Copilot が Issue を検索し、該当する Issue を見つけ、PR を作成する様子を確認します。
6. Copilot が作成したリンクから PR を確認しますが、**まだマージしないでください**。

## まとめと次のステップ

MCP と MCP サーバーが Copilot にツールを追加する仕組みを学び、Playwright MCP サーバーを追加して、ブラウザーでフィルタリング機能を手動テストし、ブランチを公開して PR を作成しました。

MCP サーバーを使って機能をテストしましたが、Copilot を拡張する方法は MCP だけではありません。次は[カスタム エージェントを作成し][next-lesson]、アクセシビリティ レビューなど、対象を絞ったタスクを効率化します。

## リソース

- [MCP とは何か、なぜ話題になっているのか][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [GitHub MCP Server][github-mcp-server]
- [GitHub MCP Registry][mcp-registry]
- [VS Code の MCP サーバー][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
