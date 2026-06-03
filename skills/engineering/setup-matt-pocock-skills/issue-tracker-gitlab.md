# Issue tracker: GitLab

このリポジトリのイシューとPRDはGitLabイシューとして存在します。すべての操作に [`glab`](https://gitlab.com/gitlab-org/cli) CLIを使います。

## 規約

- **イシューを作成**: `glab issue create --title "..." --description "..."`。複数行の説明にはheredocを使います。`--description -` を渡すとエディタが開きます。
- **イシューを読む**: `glab issue view <number> --comments`。機械可読な出力には `-F json` を使います。
- **イシュー一覧**: `glab issue list -F json`、適切な `--label` フィルタを付けます。
- **イシューにコメント**: `glab issue note <number> --message "..."`。GitLabはコメントを「note」と呼びます。
- **ラベルを適用 / 削除**: `glab issue update <number> --label "..."` / `--unlabel "..."`。複数ラベルはカンマ区切りまたはフラグの繰り返しで指定できます。
- **クローズ**: `glab issue close <number>`。`glab issue close` はクローズコメントを受け付けないので、先に `glab issue note <number> --message "..."` で説明を投稿してからクローズします。
- **マージリクエスト**: GitLabはPRを「マージリクエスト」と呼びます。`glab mr create`、`glab mr view`、`glab mr note` などを使います — `gh pr ...` と同じ形で、`pr` の代わりに `mr`、`comment`/`--body` の代わりに `note`/`--message` を使います。

リポジトリは `git remote -v` から推測します — `glab` はクローン内で実行するとこれを自動で行います。

## スキルが「イシュートラッカーに公開する」と言ったとき

GitLabイシューを作成します。

## スキルが「該当チケットを取得する」と言ったとき

`glab issue view <number> --comments` を実行します。
