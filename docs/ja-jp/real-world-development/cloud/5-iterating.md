---
title: "演習 5 - GitHub Copilot の作業を反復する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

## 作業をレビューする

このラボでは、GitHub Copilot と一緒にユーザー エクスペリエンスを改善し、機能を追加する複数のタスクに取り組みました。コードにドキュメントを追加し、デザイン チームが反復できる関連ゲーム機能を作成し、ハイ コントラストとライト モードの切り替えを含むアクセシビリティ機能を実装するよう Copilot に依頼しました。コード変更を確認し、必要に応じて Copilot にフィードバックを与えましょう。

### シナリオ

生成 AI を利用しても、ソフトウェア設計と DevOps の基本は変わりません。生成コードをレビューし、通常の DevOps プロセスを進める必要があります。チーム全体にレビューを依頼する前に、ドキュメント、関連ゲーム機能、アクセシビリティ機能について GitHub Copilot が提案した内容を確認します。

## GitHub Copilot cloud agent のセキュリティ

Copilot cloud agent は非同期で、直接監視されずにタスクを実行します。安全性を確保するため、次のような制約があります。

- Copilot はリポジトリへの読み取りアクセスを持ち、書き込みできるのは作業用ブランチ**のみ**です。
- cloud agent は GitHub Actions 内で、作業用の一時的な環境を別に作成して実行します。
- GitHub Actions ワークフローを実行するには、人間による承認が必要です。
- [外部リソースへのアクセスは既定で制限されます](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)。MCP サーバーも対象です。

## 生成されたドキュメントをレビューする

まず、Copilot cloud agent が作成した最初のプル リクエスト (PR) を確認します。GitHub.com の通常の PR インターフェイスを使います。

> [!NOTE]
> PR を確認するとき、GitHub Copilot がファイアウォールでブロックされたという警告が表示される場合があります。外部リソースへのアクセス (外部 MCP サーバーへの呼び出しを含む) は既定で制限されるため、これは**想定どおり**です。必要であれば、[Copilot cloud agent のファイアウォールを構成または無効化][agent-firewall]できます。

1. github.com のリポジトリに戻ります。
2. **Pull Requests** を選択して PR の一覧を開きます。
3. **Add missing documentation** または類似のタイトルの PR を開きます。

> [!NOTE]
> Copilot が作業中の場合、PR のタイトルに **[WIP]** が含まれています。作業が完了するまで待ちます。数分かかる場合があるため、その間にこれまでの学びを振り返ってください。

4. PR が準備できたら **Files changed** タブを選び、変更を確認します。

    ![Files changed タブ](../../../_images/shared-pr-files-changed.png)

5. TSDoc のドキュメント コメントなど、新たに更新されたコードとドキュメントを確認します。正確な変更内容は状況によって異なります。演習 2 で確認したカスタム指示ファイルに基づく、TSDoc コメント、TypeScript の規約、ファイル ヘッダーを確認してください。
6. 問題がなければ **Conversation** タブに戻り、下にスクロールします。
7. ワークフローの承認待ちを示す表示を探します。
8. 承認待ちの場合は **Approve and run workflows** を選択します。

   ![ワークフローを承認して実行する](../../../_images/shared-approve-workflows.png)

9. ワークフローが PR のチェックに追加されます。問題がなければ、単一 Astro アプリのプロジェクト チェックが成功します。完了まで数分かかることがあります。

## GitHub Copilot に変更を依頼する

PR で Copilot と作業するのは一方通行ではありません。チーム メンバーに依頼するように、PR やコードのインライン コメントで Copilot にメンションできます。Copilot はコメントを確認し、修正するための新しいセッションを開始します。結果は予測できないため、必須のプロンプトはありません。次のような修正を依頼できます。

- 各コード ファイルの先頭に、内容を説明するコメント ヘッダーを追加する。
- TypeScript と Astro ファイルに TSDoc のドキュメント コメントを追加する。
- Astro アプリの構成を説明する README を作成する。

1. **@copilot** をメンションしてドキュメントの変更を依頼するコメントを追加します。上記の例や、コードベースに追加したいドキュメントの案を使ってください。
2. **View Session** を選び、Copilot が作業する様子を確認します。Copilot は更新のために新しいセッションを開始します。
3. **Back to pull request** を選ぶと PR に戻れます。

    ![プル リクエストに戻る](../../../_images/ex7-back-to-pr.png)

4. Copilot の変更が完了したら、PR に新しいコミットが表示されます。
5. **Files changed** タブで変更をレビューします。

納得できるまで反復してください。問題がなければ、ドラフト PR をレビュー可能な状態にして `main` ブランチへマージします。

![レビュー可能な状態にする PR](../../../_images/ex7-ready-for-review.png)

## 関連ゲーム機能をレビューする

ゲーム詳細ページに関連ゲームを表示する Issue について、Copilot が作成した PR を確認します。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Show related games on the game details page** または類似のタイトルの PR を選択します。
4. **Files changed** タブで生成されたコードをレビューします。
5. 問題がなければ **Conversation** タブに戻り、下にスクロールします。
6. ワークフローの承認待ちを示す表示を探します。
7. 承認待ちの場合は **Approve and run workflows** を選択します。

   ![ワークフローを承認して実行する](../../../_images/shared-approve-workflows.png)

8. PR のチェックにワークフローが追加されます。問題がなければ、単一 Astro アプリのプロジェクト チェックが成功します。
9. **任意:** Codespace でこのブランチをチェックアウトし、関連ゲーム機能を手動テストできます。Codespace のターミナルを開き、Copilot が作成したブランチ名 (例: **copilot/fix-8**) に `<branch-name>` を置き換えて、次のコマンドを実行します。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

Copilot が関連ゲーム機能を作成しました。前の PR と同じように、新しいコメントで Copilot に変更を依頼して反復できます。たとえば、表示する関連ゲームの数を調整したり、この機能を割り当てる前にカスタム指示を更新したため追加されなかったコメント ヘッダーや TSDoc コメントを依頼したりできます。**Conversation** タブにコメントを追加すると、Copilot が新しいセッションを開始します。

## アクセシビリティ機能をレビューする

最後に、アクセシビリティ用カスタム エージェントが実装した機能を確認します。この PR には、演習 3 で依頼したハイ コントラスト モードと、演習 4 でミッション コントロールから追加を依頼したライト モードが含まれるはずです。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Add high contrast mode to website** または類似のタイトルの PR を選択します。

> [!NOTE]
> Copilot が作業中の場合、PR のタイトルに **[WIP]** が含まれています。完了まで待ちます。数分かかることがあります。

4. **Files changed** タブで生成されたコードをレビューします。
5. 実装を確認するときは、特に次の点に注意してください。
   - モードを切り替える UI コンポーネント
   - 利用者の設定を保持する local storage の使い方
   - ハイ コントラストとライト モードの CSS やスタイル変更
   - アクセシビリティ属性 (ARIA ラベル、キーボード操作など)
   - モード切り替えを処理する JavaScript/TypeScript コード
6. 問題がなければ **Conversation** タブに戻り、下にスクロールします。
7. ワークフローの承認待ちを示す表示を探します。
8. 承認待ちの場合は **Approve and run workflows** を選択します。

   ![ワークフローを承認して実行する](../../../_images/shared-approve-workflows.png)

9. PR のチェックにワークフローが追加されます。問題がなければプロジェクト チェックが成功します。
10. **任意:** Copilot が作成したブランチを Codespace でチェックアウトし、アクセシビリティ機能を手動でテストできます。ターミナルで次を実行します。`<branch-name>` は Copilot が作成したブランチ名に置き換えます。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    アプリを起動し、ハイ コントラストとライト モードの切り替えが動作し、ページを再読み込みしても設定が保持されることをブラウザーで確認します。

アクセシビリティ用カスタム エージェントが、ベスト プラクティスに沿うよう Copilot を導いたことを確認してください。問題や改善点があれば、これまでの PR と同じようにコメントで **@copilot** に更新を依頼できます。

## 任意の演習 — 委任を続ける

cloud agent は、実際のバックログ項目を渡して別の作業に取り組めるときに効果を発揮します。リポジトリに Issue を追加し、Copilot に割り当てる練習をしましょう。たとえば次の機能を依頼できます。

- ゲーム詳細ページに支援者向け問い合わせフォームを作る。
- ゲーム一覧ページにページネーションを追加する。
- データ アクセス ヘルパーに入力検証とエラー処理を追加する。

## まとめ

Cloud agent 環境のワークショップを完了しました。

- リポジトリに含まれるカスタム指示ファイルを確認し、cloud agent の出力への影響を確認しました。
- Copilot cloud agent に Issue を割り当て、環境の準備、計画、非同期の実行を観察しました。
- アクセシビリティ用カスタム エージェントを作成して使い、ハイ コントラストとライト モードを追加しました。
- Copilot agents ページをミッション コントロールとして使い、実行中にアクセシビリティのセッションを監視し、指示を追加しました。
- cloud agent の PR をレビューして反復し、**@copilot** に修正を依頼し、ワークフローを承認しました。

## レビューと次のステップ

Cloud agent のワークショップは完了です。ほかの環境で同様の作業をしたい場合は、次のワークショップを確認してください。

- 🖥️ **[VS Code ワークショップ](../../vscode/)** — IDE から Copilot Chat の agent mode と MCP 統合を試します。
- 💻 **[CLI ワークショップ](../../cli/)** — Plan と Autopilot、エージェント スキル、QA カスタム エージェント、Playwright MCP、Agent Merge、任意の `/delegate` を使い、ターミナルでレビュー済みの変更を 2 つリリースします。

自分のリポジトリでは、次のような作業も試せます。

- リファクタリングやテスト カバレッジの Issue を cloud agent に割り当てる。
- 別の分野向けのカスタム エージェントを作成する。
- 別の技術スタック向けに `copilot-setup-steps.yml` を設定する。

## リソース

- [GitHub Copilot][github-copilot]
- [Copilot agents について][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent のセットアップ ワークフローのベスト プラクティス][cloud-agent-best-practices]
- [Copilot cloud agent のファイアウォールを構成する][agent-firewall]

---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall
[previous-lesson]: ../4-managing-agents/
