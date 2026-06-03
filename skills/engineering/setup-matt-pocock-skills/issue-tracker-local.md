# Issue tracker: Local Markdown

このリポジトリのイシューとPRDは `.scratch/` 内のmarkdownファイルとして存在します。

## 規約

- 1機能につき1ディレクトリ: `.scratch/<feature-slug>/`
- PRDは `.scratch/<feature-slug>/PRD.md`
- 実装イシューは `.scratch/<feature-slug>/issues/<NN>-<slug>.md`、`01` から番号付け
- トリアージ状態は各イシューファイル上部付近の `Status:` 行に記録（ロール文字列は `triage-labels.md` を参照）
- コメントと会話履歴はファイル末尾の `## Comments` 見出しの下に追記

## スキルが「イシュートラッカーに公開する」と言ったとき

`.scratch/<feature-slug>/` 下に新しいファイルを作成します（必要ならディレクトリも作成）。

## スキルが「該当チケットを取得する」と言ったとき

参照されたパスのファイルを読みます。通常はユーザーがパスまたはイシュー番号を直接渡します。
