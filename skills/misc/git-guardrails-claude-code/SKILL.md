---
name: git-guardrails-claude-code
description: 危険な git コマンド (push, reset --hard, clean, branch -D など) を実行前にブロックする Claude Code フックをセットアップします。破壊的な git 操作を防ぎたい、git 安全フックを追加したい、Claude Code 内で git push/reset をブロックしたい場合に使用します。Use when user wants to prevent destructive git operations, add git safety hooks, or block git push/reset in Claude Code. トリガー: git ガードレール, git フック, push 禁止, reset 禁止, 危険な git コマンド.
---

# Git ガードレールのセットアップ

Claude が実行する前に危険な git コマンドを横取りしてブロックする PreToolUse フックをセットアップします。

## ブロック対象

- `git push` (`--force` を含む全バリアント)
- `git reset --hard`
- `git clean -f` / `git clean -fd`
- `git branch -D`
- `git checkout .` / `git restore .`

ブロックされると、Claude にはこれらのコマンドへのアクセス権がない旨のメッセージが表示されます。

## 手順

### 1. スコープを確認する

ユーザーに確認します: **このプロジェクトのみ** (`.claude/settings.json`) か **全プロジェクト** (`~/.claude/settings.json`) のどちらにインストールするか。

### 2. フックスクリプトをコピーする

同梱スクリプトは次の場所にあります: [scripts/block-dangerous-git.sh](scripts/block-dangerous-git.sh)

スコープに応じてコピー先を選びます:

- **プロジェクト**: `.claude/hooks/block-dangerous-git.sh`
- **グローバル**: `~/.claude/hooks/block-dangerous-git.sh`

`chmod +x` で実行権限を付与します。

### 3. settings にフックを追加する

該当する settings ファイルに追加します:

**プロジェクト** (`.claude/settings.json`):

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/block-dangerous-git.sh"
          }
        ]
      }
    ]
  }
}
```

**グローバル** (`~/.claude/settings.json`):

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "~/.claude/hooks/block-dangerous-git.sh"
          }
        ]
      }
    ]
  }
}
```

settings ファイルが既に存在する場合は、既存の `hooks.PreToolUse` 配列にフックをマージします。他の設定を上書きしないでください。

### 4. カスタマイズを確認する

ブロック対象リストにパターンを追加・削除したいか、ユーザーに確認します。希望に応じてコピーしたスクリプトを編集します。

### 5. 検証する

簡単なテストを実行します:

```bash
echo '{"tool_input":{"command":"git push origin main"}}' | <path-to-script>
```

終了コード 2 で終了し、stderr に BLOCKED メッセージを出力するはずです。
