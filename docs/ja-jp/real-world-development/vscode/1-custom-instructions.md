---
title: "演習 1 - カスタム指示 (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Agent mode →][next-lesson]

生成 AI を利用するときはコンテキストが重要です。タスクを特定の方法で進めたい場合や、Copilot に背景情報を伝えたい場合は、そのコンテキストを使えるようにします。[指示ファイル][instruction-files]は、コード生成の指針を Copilot に伝える方法の 1 つです。

この演習では、次の操作を行います。

- リポジトリのカスタム指示とパスに応じた指示ファイルを使い、プロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメント標準を Copilot に伝えます。
- 現在の指示のもとでフィルタリング用のデータ部分 (発行元ヘルパー) を生成します。
- `.github/copilot-instructions.md` にリポジトリ全体の標準を追加します。
- 同じプロンプトを再実行し、生成コードが新しい標準に従うことを確認します。
- 指示の更新とフィルタリングの基盤を `main` にコミットし、次の演習で新しい指針を使えるようにします。

> [!CAUTION]
> 生成コードが、設定した標準から外れる場合があります。Copilot の動作は確率的です。この演習では、出力のすべての文字を一致させるのではなく、指示の更新後に動作がどう変わるかを確認します。

## 指示ファイル

### シナリオ

Tailspin Toys には開発プラクティスのガイドラインがあります。

- データ レイヤーには必ずユニット テストを用意します。
- UI はダーク モードで、現代的な見た目にします。
- TSDoc のドキュメント コメントをコードに追加します。
- 各ファイルの先頭に、内容を説明するコメント ブロックを追加します。

指示ファイルを使い、Copilot がこれらのプラクティスに沿うようにします。

### カスタム指示

カスタム指示を使うと、コーディング スタイルや要件を Copilot に伝え、生成される提案を調整できます。リポジトリ全体または特定のファイル種別に適用する指示を作成できます。

- `.github/copilot-instructions.md` は、リポジトリに対する**すべて**の Copilot リクエストで使われる指示ファイルです。技術スタック、開発対象の概要、ベスト プラクティスなど、プロジェクト全体の情報を記載します。
- `.github/instructions/*.instructions.md` は、言語やファイルの種類、UI コンポーネントの作成、ユニット テストなど、特定のタスク向けの指示です。

> [!NOTE]
> IDE では、指示ファイルは Copilot Chat のコード生成に使われますが、コード補完や次の編集候補には使われません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、リポジトリ全体の指示と、`applyTo` frontmatter を持つ `*.instructions.md` ファイルを使います。
>
> Copilot は AGENTS.md や CLAUDE.md など、ほかの標準形式の指示ファイルにも対応しています。詳細は[カスタム指示のサポート][custom-instructions-support]を参照してください。

### 指示ファイルを管理するためのベスト プラクティス

サンプル プロジェクトには、指示ファイルの代表的な構成を示す例が含まれています。

- `copilot-instructions.md` には、開発対象、プロジェクト構成、全体に適用する標準などのプロジェクト レベルの情報を記載します。
- `*.instructions.md` には、ユニット テスト、Astro コンポーネント、データ レイヤーなどのファイル種別や、特定のタスクに向けた指示を記載します。
- 自然な言葉を使い、明確なガイダンスと、コードのよい例・悪い例を示します。

指示ファイルや AI の使い方に唯一の正解はありません。プロジェクトに合う方法を試しながら見つけましょう。

> [!TIP]
> GitHub Copilot を使うプロジェクトには、充実した指示ファイルが役立ちます。このプロジェクトには [UI の更新][ui-instructions]や [Astro][astro-instructions]向けなど、複数の例があります。
>
> Copilot に指示ファイルを作成させることもできます。VS Code の **チャットの構成 → エージェントの指示を生成**や、Copilot CLI の `/init` など、環境によって操作が異なります。必要な場合は各環境のレッスンで説明します。
>
> テンプレートを探している場合は、指示ファイル、カスタム エージェント、その他のリソースをまとめた [awesome-copilot][awesome-copilot] を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム指示を確認する

リポジトリに含まれる指示ファイルを確認します。プロジェクト全体に適用される `copilot-instructions.md` と、タスク別の `*.instructions.md` ファイルがあります。エディターまたは GitHub Web UI で開きます。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの概要と、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** 内の **GitHub Actions Workflows** の指針も、Copilot とのあらゆる作業に適用されます。
3. `.github/instructions` フォルダーを開き、Astro、Drizzle データ レイヤー、テストなどの指示を確認します。
4. `.github/instructions/unit-tests.instructions.md` を開き、`applyTo` がリポジトリ ルートからの glob であることを確認します。たとえば `**/*.test.ts` に一致する TypeScript のテスト ファイルに適用されます。
5. このプロジェクトのユニット テスト作成に関する指針を確認します。
6. `.github/instructions/drizzle.instructions.md` の末尾で、`unit-tests.instructions.md` などの指示ファイルや既存ファイルへのリンクを確認します。指示を小さく再利用可能なファイルに分け、Copilot が参考にできる例を示せます。ここにあるパスは指示ファイルからの相対パスです。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはプロジェクトのコーディング標準が記載されていますが、コード内のドキュメント化はまだ必須ではありません。次の手順で TSDoc コメントとファイル ヘッダーのルールを追加します。

## 変更用ブランチを作成する

ベスト プラクティスに従って、新しいブランチで作業します。

1. 前の演習で使った Codespace に戻ります。
2. <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) で新しいターミナルを開きます。
3. 新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions
   ```

## 指示を更新する前に Copilot Chat を使う

> [!TIP]
> **Copilot Chat を開く**
>
> 次の作業を始める前に Codespace に戻り、Copilot Chat パネルを開き、**新しいチャット**を選択して新しい会話を始めます。モードとモデルの選択は演習ごとに異なります。必要な場合は各手順で説明します。

指示ファイルの効果を確認するため、まず現在の状態でプロンプトを送り、後で指示を更新して同じプロンプトを再送します。

1. Copilot に必要なコンテキストだけを与えるため、前の演習から開いているエディター タブを閉じます。
2. ヘルパーを置くファイルとして `src/lib/publishers.ts` を開きます。
3. Chat ビューのエージェント一覧で **Agent** を選び、ファイル変更を適用できるようにします。

   ![Chat ビューでエージェントを選択する画面](../../../_images/shared-chat-mode-selector.png)

4. 次のプロンプトを送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot はプロジェクトを確認し、ヘルパーとテストを更新します。
6. 提案されたヘルパーが、`db` クライアントを最初の引数として受け取り、型付きの発行元配列を返す関数であることを確認します。これは `src/lib/*.ts` に適用される `.github/instructions/drizzle.instructions.md` の規約に基づいています。
7. 提案されたコードに TSDoc のドキュメント コメントとファイル レベルのコメント ヘッダーが**ない**ことを確認します。

> [!CAUTION]
> Copilot は確率的に動作するため、指示なしでもコメントを追加する場合があります。その場合も問題ありません。指示の更新後に動作が一貫することが重要です。

## リポジトリ全体に適用する標準を追加する

`.github/copilot-instructions.md` を開き直します。27 行目付近の **Code formatting requirements** セクションを探してください。標準は記載されていますが、コード内ドキュメントのルールはありません。

既存の標準の直後に、次の Markdown を追加します。

```markdown
- Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
- Before imports or any code, add a comment block to the file that explains its purpose.
```

ファイルを保存します。

> [!TIP]
> 前のレッスンで確認したように、リポジトリ全体の指示 (`.github/copilot-instructions.md`) や、言語、ファイル種別、タスクに応じた `*.instructions.md` を使えます。今回のドキュメント コメントのような全体標準はリポジトリの指示に記載します。

## プロンプトを再実行して変化を確認する

1. Copilot Chat に戻り、**新しいチャット**を選んでコンテキストをクリアします。
2. `src/lib/publishers.ts` を選び、Copilot が対象ファイルに集中できるようにします。
3. 先ほどと**同じプロンプト**を送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. ファイルの先頭に、次のようなコメント ブロックが追加されていることを確認します。

   ```typescript
   /**
    * Tailspin Toys クラウドファンディング プラットフォーム用の発行元データ アクセス ヘルパーです。
    * データベースから発行元情報を取得する関数を提供します。
    */
   ```

5. 関数に次のような TSDoc コメントが含まれていることを確認します。

   ```typescript
   /**
    * すべての発行元の ID と名前の一覧を返します。
    *
    * @param db - Drizzle データベース クライアントです。
    * @returns 発行元オブジェクトの配列に解決される Promise です。
    */
   ```

新しいプロジェクト標準に従って Copilot を導き、次の演習で使うコードに適用しました。

## 指示をコミットしてブランチをプッシュする

指示ファイルもほかのプロジェクト ファイルと同様に、ソース管理で管理します。変更をコミットしてブランチをプッシュします。

1. <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) で新しいターミナルを開きます。
2. 次のコマンドを実行し、指示とヘルパーの変更を確認します。

   ```bash
   git status
   ```

3. 指示の更新とヘルパーの基盤、Copilot が変更した関連ファイル (テストなど) をステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # git status に追加の変更 (テストなど) が表示される場合は、それらも追加します。
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. ブランチをリポジトリにプッシュします。

   ```bash
   git push -u origin custom-instructions
   ```

## プル リクエストを作成してマージする

プッシュしたブランチから PR を作成し、バックログにあるドキュメント標準の Issue と関連付けます。GitHub ツールはすでにプロジェクトに接続されているため、Copilot に Issue を探して PR を作成し、マージするよう依頼します。

> [!NOTE]
> Copilot が GitHub 上で操作するのはこの演習が初めてです。プロジェクト テンプレートでは GitHub のツールがあらかじめ設定されています。Copilot が初めて利用するとき、VS Code で GitHub へのサインインを求められる場合があります。画面の案内に従ってください。後の演習で、この接続に使われる Model Context Protocol について学びます。

1. Codespace で Copilot Chat を開きます。
2. <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) を押して Copilot Chat ビューを開き、エージェント一覧で **Agent** が選択されていることを確認します。
3. 指示ファイル更新の Issue を検索し、現在のブランチから PR を作成して、指示の更新と発行元ヘルパーの基盤を説明するよう Copilot に依頼します。

   ```plaintext
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot が Issue を探して PR を作成する様子を確認します。
5. GitHub 操作の **Allow** を求められた場合は、コマンドを確認して必要な操作を許可します。
6. PR が作成されたら、次のプロンプトでマージしてローカル ブランチを `main` に戻すよう依頼します。

   ```plaintext
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. GitHub 操作やシェル コマンドの **Allow** を求められた場合は、内容を確認して許可します。

GitHub Copilot の支援で PR を作成し、マージしました。

## まとめと次のステップ

Copilot が指示ファイルからコンテキストを取得する仕組みを確認し、VS Code の Copilot Chat で次の作業を行いました。

- 既存の指示のもとでコード生成を依頼し、生成内容を確認しました。
- `.github/copilot-instructions.md` にリポジトリ全体の標準を追加しました。
- 同じプロンプトを再実行し、新しい標準がコードに反映されることを確認しました。
- 指示の更新とヘルパーの基盤をコミットし、次の演習に向けて `main` に反映しました。

次は[agent mode][next-lesson]で指示を適用し、Copilot にコードベース全体にわたる機能を追加させます。

## リソース

- [GitHub Copilot のカスタム指示ファイル][instruction-files]
- [カスタム指示を作成するためのベスト プラクティス][instructions-best-practices]
- [Copilot のカスタム指示を改善する 5 つのヒント][copilot-instructions-five-tips]
- [GitHub Copilot の個人用カスタム指示][personal-instructions]
- [Awesome Copilot — 指示ファイルなどのコレクション][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
