---
title: "演習 1 - カスタム指示 (Cloud agent)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Copilot cloud agent →][next-lesson]

生成 AI を利用するときはコンテキストが重要です。タスクを特定の方法で進めたい場合や、Copilot に事前知識を与えたい場合は、そのコンテキストを利用できるようにします。[指示ファイル][instruction-files]を使うと、Copilot に実行内容だけでなく方法も伝えられます。

この演習では、次の操作を行います。

- リポジトリのカスタム指示とパスに応じた指示ファイルを使い、プロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメント標準を Copilot に伝えます。
- `.github/copilot-instructions.md` にリポジトリ全体の標準を追加します。

> [!NOTE]
> VS Code や CLI の環境とは異なり、この演習では変更前後のプロンプトを比較しません。Copilot cloud agent は GitHub Issue で非同期に動作するため、リアルタイムで影響を比較することが難しいためです。後の演習で cloud agent が作成したプル リクエストをレビューするときに、指示ファイルの影響を確認します。

## 指示ファイル

### シナリオ

Tailspin Toys には開発プラクティスに関するガイドラインがあります。

- データ レイヤーには必ずユニット テストを用意します。
- UI はダーク モードで、現代的な見た目にします。
- TSDoc のドキュメント コメントをコードに追加します。
- 各ファイルの先頭に、ファイルの役割を説明するコメント ブロックを追加します。

指示ファイルでこれらのプラクティスを Copilot に伝えます。

### カスタム指示

カスタム指示を使うと、コーディング スタイルや要件を Copilot に伝え、より適切なコード生成を促せます。リポジトリ全体または特定の種類のファイルに向けた指示を作成できます。

- `.github/copilot-instructions.md` は、リポジトリへの**すべての**リクエストで Copilot に送られます。多くのチャットや CLI のリクエストに関係するプロジェクト情報を記載します。技術スタック、開発対象の概要、ベスト プラクティス、全体に適用するガイダンスなどが含まれます。
- `.github/instructions/*.instructions.md` は、特定のタスクやファイルの種類向けに作成できます。TypeScript や Astro などの言語や、UI コンポーネントやユニット テストの作成などを対象にできます。

> [!NOTE]
> IDE では、指示ファイルは Copilot Chat のコード生成にのみ使われ、コード補完や次の編集候補には使われません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、リポジトリ全体の指示と `applyTo` frontmatter を持つ `*.instructions.md` ファイルを使います。
>
> Copilot は AGENTS.md や CLAUDE.md など、ほかの標準形式の指示ファイルにも対応しています。詳細は[カスタム指示のサポート][custom-instructions-support]を参照してください。

### 指示ファイルを管理するためのベスト プラクティス

このワークショップでは、サンプル プロジェクトの指示ファイルを例として紹介します。

- `copilot-instructions.md` には、開発対象の説明、プロジェクト構成、全体に適用するコーディング標準など、プロジェクト全体の指針を記載します。
- `*.instructions.md` には、ユニット テスト、Astro コンポーネント、データ レイヤーなどのファイル種類や特定のタスクに向けた指示を記載します。
- 自然な言葉を使い、明確なガイダンスと、コードのよい例・悪い例を示します。

指示ファイルの作成方法や AI の使い方に唯一の正解はありません。実際に試し、プロジェクトに合う方法を見つけましょう。

> [!TIP]
> GitHub Copilot を使うプロジェクトには、充実した指示ファイルが役立ちます。このプロジェクトには [UI の更新][ui-instructions]や [Astro][astro-instructions]など、さまざまなタスク用の例があります。
>
> Copilot に指示ファイルを作成させることもできます。VS Code の **チャットの構成 → エージェントの指示を生成**や、Copilot CLI の `/init` など、環境ごとに操作が異なります。必要な場合は、利用中の環境向けのレッスンで説明します。
>
> テンプレートを探している場合は、指示ファイル、カスタム エージェント、その他のリソースをまとめた [awesome-copilot][awesome-copilot] を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム指示ファイルを確認する

リポジトリに含まれる指示ファイルを読みます。プロジェクト全体に適用される `copilot-instructions.md` と、タスク別の `*.instructions.md` ファイルがあります。エディターまたは GitHub Web UI で開いてください。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの概要と、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** 内の **GitHub Actions Workflows** の指針も、Copilot とのあらゆる作業に適用されます。
3. `.github/instructions` フォルダーを開き、Astro、Drizzle データ レイヤー、テストなどの指示を確認します。
4. `.github/instructions/unit-tests.instructions.md` を開きます。`applyTo` はリポジトリ ルートからの glob で、たとえば `**/*.test.ts` に一致する TypeScript のテスト ファイルに適用されます。
5. このプロジェクトのユニット テスト作成に関する指針を確認します。
6. `.github/instructions/drizzle.instructions.md` の末尾で、`unit-tests.instructions.md` などの指示ファイルやプロジェクト内ファイルへのリンクを確認します。大きな指示を小さく再利用可能なファイルに分け、コード生成の例を示せます。ここにあるパスはリポジトリ ルートではなく、指示ファイルからの相対パスです。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはプロジェクトのコーディング標準が記載されていますが、コード内のドキュメント化はまだ必須ではありません。次の手順で TSDoc コメントとファイル ヘッダーのルールを追加します。

## リポジトリ全体に適用する標準を追加する

この演習で行う編集は、コード内の TSDoc コメントとファイル ヘッダーを必須にするプロジェクト全体のルールを追加することです。後の演習で Issue を割り当てるとき、cloud agent がこのルールを読み取ります。

まず変更用ブランチを作成します。cloud agent は Issue の対象ブランチにある指示を読み取りますが、変更をコミットするためにブランチを使います。

1. Codespace のターミナルで新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

`.github/copilot-instructions.md` は Copilot にプロジェクト全体の情報を伝えるファイルです。コーディング標準を追加しましょう。

1. `.github/copilot-instructions.md` を開き直します。
2. 27 行目付近にある **Code formatting requirements** セクションを探します。既存の標準には、コード内のドキュメント化に関するルールがありません。
3. 既存の標準の直後に、次の Markdown を追加します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 指示ファイルは、リポジトリ全体に適用する `.github/copilot-instructions.md` と、言語、ファイル種別、タスクごとの `*.instructions.md` に配置できます。今回追加したドキュメント コメントのようなプロジェクト全体の標準は、リポジトリの指示ファイルに記載します。

## 指示の変更をコミット、プッシュ、マージする

cloud agent は Issue の対象ブランチから作業を開始します。次の演習で `main` を対象に Issue を割り当てるため、cloud agent がこの指示を使えるように、変更を `main` にマージする必要があります。

1. 変更をステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチをプッシュします。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. github.com で `custom-instructions-cloud` から `main` へのプル リクエストを作成し、マージします。次の演習で割り当てる Issue に取り組む際、cloud agent は更新された指示を読み取ります。

> [!TIP]
> このワークショップでは、ブランチを作らずに `main` へ直接コミットしても構いません。実際のプロジェクトで一般的な作業方法を再現するため、ここではブランチを使っています。

## まとめと次のステップ

このプロジェクトで Copilot が指示ファイルを使う方法を確認し、`.github/copilot-instructions.md` にリポジトリ全体の標準を追加しました。残りの演習で cloud agent が作成するプル リクエストを確認すると、この標準が適用されていることが分かります。

次は[最初の Issue を Copilot cloud agent に割り当てます][next-lesson]。

## リソース

- [GitHub Copilot のカスタム指示ファイル][instruction-files]
- [カスタム指示を作成するためのベスト プラクティス][instructions-best-practices]
- [Copilot のカスタム指示を改善する 5 つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot — 指示ファイルなどのコレクション][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
