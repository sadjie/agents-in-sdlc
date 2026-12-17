---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前の演習では、Copilot cloud agent にユーザー エクスペリエンスの改善や機能追加を目的とする 3 つのタスクを依頼しました。cloud agent は非同期かつ自律的に作業しますが、タスクを監視することも大切です。

GitHub.com の[エージェント ページ][agents-page]など、cloud agent に割り当てたタスクを管理する方法はいくつかあります。このミッション コントロールでは、オープンなプル リクエスト (PR) があるタスクを一覧で確認できます。作業内容を調べたり、進行中のセッションに指示を追加したりできます。

このレッスンでは、エージェント ページでタスクを監視し、実行中のセッションに指示して機能を追加します。

## シナリオ

ハイ コントラスト モードを作成するようエージェントに依頼した後、チームはライト モードも追加したいと考えました。サイトのスタイルを更新し、切り替え機能を追加する作業をすでに進めているため、ライト モードも含めることが妥当です。エージェントに方向を示し、ハイ コントラストに加えてライト モードも実装するよう依頼します。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたタスクの現在の状況を確認します。

1. [Copilot agents ページ](https://github.com/copilot/agents)を開きます。
2. メイン領域と左側の領域にあるタスクの一覧を確認します。割り当てた次のタスクが表示されます。
   - コードのドキュメントを更新する。
   - ゲーム変更用の API を生成する。
   - Web サイトにハイ コントラスト モードを追加する。
3. 実行中のタスクを選択し、Copilot が実施した作業を確認します。リポジトリのチェックアウト、環境作成、MCP サーバーの設定、タスク完了に向けた操作などが含まれます。

> [!NOTE]
> 表示される手順は、Copilot の作業状況や実装方法によって異なります。

4. 右側に表示される PR パネルで、PR と変更されたファイルを確認します。

## cloud agent に指示する

実行中のタスクを確認したので、ハイ コントラスト モードの作業中にライト モードの切り替えも追加するよう依頼します。

1. ハイ コントラスト モードの追加に関連するセッションを選択します。タイトルは Copilot が付けた名前や作業状態によって異なります。

    ![ミッション コントロールのアクセシビリティ セッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了し作業が始まるまで、数分間セッションを確認します。
3. **Copilot の作業中にアクティブなセッションに指示する**ダイアログで、次のプロンプトを入力します。

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![エージェント ページで、作業中の cloud agent に指示するダイアログを示す画面](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot がプロンプトを認識し、作業に取り込んだことを確認します。

## Copilot に作業を続けてもらう

Copilot は更新されたタスクに取り組みます。メッセージを送信した時点で作業中だった手順を終えると、新しい要望を取り込みます。

ここでも数分かかることがあります。その間、これまでに学んだ内容を振り返りましょう。

## まとめと次のステップ

Copilot agents ページで cloud agent のタスクを監視し、作業中のセッションに指示する方法を確認しました。このミッション コントロールでは、進行中・完了済みのタスクを追跡し、実施内容を確認して、作業途中で範囲や指示を変更できます。

Copilot がアクセシビリティ機能を実装している間に、次は[Copilot が作成したプル リクエストを反復してレビューします][next-lesson]。

## リソース

- [Copilot agents ページ][agents-page]
- [カスタム エージェントについて][custom-agents]

---

| [← 前のレッスン: カスタム エージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
