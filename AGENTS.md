スキルは `skills/` 配下のバケットフォルダに分類する:

- `engineering/` — 日常のコード作業
- `productivity/` — 日常の非コード系ワークフローツール
- `misc/` — 残しているがほとんど使わない
- `personal/` — 自分の環境に依存し、公開はしない
- `in-progress/` — まだ出荷準備が整っていないドラフト

`engineering/`、`productivity/`、`misc/` のスキルは、すべてトップレベル `README.md` への参照と `.claude-plugin/plugin.json` のエントリを持たなければならない。`personal/`、`in-progress/`、`deprecated/` のスキルは、どちらにも登場してはならない。

トップレベル `README.md` の各スキルエントリは、スキル名を `SKILL.md` へリンクしなければならない。

各バケットフォルダは `README.md` を持ち、バケット内の全スキルを一行説明付きで列挙する。スキル名は `SKILL.md` へリンクする。
