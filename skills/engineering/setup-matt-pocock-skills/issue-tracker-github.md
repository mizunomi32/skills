# Issue tracker: GitHub

このリポジトリのイシューとPRDはGitHubイシューとして存在します。すべての操作に `gh` CLIを使います。

## 規約

- **イシューを作成**: `gh issue create --title "..." --body "..."`。複数行の本文にはheredocを使います。
- **イシューを読む**: `gh issue view <number> --comments`、`jq` でコメントをフィルタし、ラベルも取得します。
- **イシュー一覧**: `gh issue list --state open --json number,title,body,labels,comments --jq '[.[] | {number, title, body, labels: [.labels[].name], comments: [.comments[].body]}]'`、適切な `--label` と `--state` フィルタを付けます。
- **イシューにコメント**: `gh issue comment <number> --body "..."`
- **ラベルを適用 / 削除**: `gh issue edit <number> --add-label "..."` / `--remove-label "..."`
- **クローズ**: `gh issue close <number> --comment "..."`

リポジトリは `git remote -v` から推測します — `gh` はクローン内で実行するとこれを自動で行います。

## スキルが「イシュートラッカーに公開する」と言ったとき

GitHubイシューを作成します。

## スキルが「該当チケットを取得する」と言ったとき

`gh issue view <number> --comments` を実行します。
