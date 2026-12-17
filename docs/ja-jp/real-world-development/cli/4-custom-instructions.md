---
title: "レッスン 4 - カスタム指示で Copilot を導く"
description: "リポジトリの指示を確認し、ドキュメント標準を追加して、フィルタリングのコードに適用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

生成 AI を使うときはコンテキストが重要です。タスクを特定の方法で進めたい場合、その指針を Copilot が利用できるようにします。[指示ファイル][instruction-files]では、作りたいコードだけでなく、その構成方法も説明できます。フィルタリングを実装したので、Copilot が参照した指示を確認し、ドキュメント標準を追加してコードに適用します。

このレッスンでは、次の操作を行います。

- リポジトリの指示とパスに応じた指示ファイルがエージェントに届く仕組みを確認します。
- コーディング標準を守るために指示ファイルを更新します。
- 指示ファイルがコードに与える影響を確認します。

## シナリオ

Tailspin Toys には開発プラクティスのガイドラインがあります。

- コメントはコードを言い換えるのではなく、意図や自明でない判断を説明します。
- `db/` と `src/lib/` のエクスポート関数は、目的、引数、戻り値を TSDoc/JSDoc で記述します。該当する場合は注入可能な `db` 引数も含めます。
- 再利用可能な Astro コンポーネントは `Props` の契約を説明し、関連コードが変わったらコメントも更新します。
- 既存のフォーマットと lint の指針を維持します。

指示ファイルを使い、Copilot がこれらのプラクティスに沿って作業できるようにします。

## 指示ファイル

カスタム指示を使うと、コーディング スタイルや要件を Copilot に伝え、より適切な提案やコードを生成できます。リポジトリ全体に適用する指示と、特定のファイルに適用する指示を作成できます。

- `.github/copilot-instructions.md` は、リポジトリへのすべてのリクエストで Copilot に送られる指示ファイルです。多くのリクエストに関係するプロジェクト全体の情報を記載します。
- `.github/instructions/*.instructions.md` は、特定の言語、ファイル種別、タスクに向けたガイドラインです。

> [!NOTE]
> 環境によって、その他の指示形式のサポート状況は異なります。形式を利用する前に、[カスタム指示のサポート リファレンス][custom-instructions-support]を確認してください。

## このプロジェクトのカスタム指示を確認する

スターター プロジェクトに含まれる指示を確認し、変更前の状態を把握します。

1. Codespace に戻ります。
2. Codespaces エディターで `.github/copilot-instructions.md` を開きます (ターミナルではありません)。
3. プロジェクトの概要と、リポジトリ内のすべての Copilot 操作に適用されるガイダンスを確認します。
4. `.github/instructions` フォルダーを開き、Astro、Drizzle データ レイヤー、テストなどの指示ファイルを確認します。
5. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` が対象ファイルを指定する glob であることを確認します。
6. `.github/instructions/drizzle.instructions.md` と、ほかの指示ファイルやプロジェクト内ファイルへのリンクを確認します。大きな指示を再利用できる小さなファイルに分け、Copilot が参考にできる例を示せます。

## チームのガイダンスに合わせて指示を更新する

ここまで作成したファイルにはよい基盤がありますが、TypeScript に新しい TSDoc コメントを追加する標準が不足しています。`copilot-instructions.md` の **Code formatting guidance** セクションを探し、最後の箇条書きとして次を追加します。

```markdown
- All new TypeScript should contain TSDocs comments for documentation purposes.
```

ファイルは自動的に保存されます。

## 更新したガイダンスを適用する

Copilot CLI は会話の開始時にリポジトリの指示を読み込みます。更新した指示を適用するには、フィルタリングの会話を終了して再開します。

1. 会話が開いている場合は `/exit` を入力します。Copilot CLI は会話を自動的に保存します。
2. `game-filters-cli` ブランチのリポジトリ ルートで、保存した会話を再開します。

   ```bash
   copilot --resume
   ```

   会話を選ぶよう求められた場合は、フィルタリングの会話を選び、`game-filters-cli` ブランチがチェックアウトされていることを確認します。
3. 更新した指示を適用するよう Copilot に依頼します。

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. `/diff` を入力して変更された TypeScript ファイルを確認します。新しい TSDoc コメントが正確に説明されていることを確認します。

## まとめと次のステップ

Copilot CLI が指示ファイルを利用する仕組みを確認し、新しい標準をフィルタリング機能に適用しました。次は[再利用可能な quality-checks スキルをカスタマイズして実行し][next-lesson]、lint とテストが一貫して実行されるようにします。

## リソース

- [Copilot CLI のカスタム指示を追加する][instruction-files]
- [カスタム指示のサポート][custom-instructions-support]
- [効果的なカスタム指示を作成するためのベスト プラクティス][instructions-best-practices]
- [Awesome Copilot — 指示ファイルなどのコレクション][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
