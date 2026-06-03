---
name: scaffold-exercises
description: セクション、問題、解答、解説を含む演習ディレクトリ構造を作成し、リントを通過させます。演習をスキャフォールドしたい、演習スタブを作りたい、新しいコースセクションをセットアップしたい場合に使用します。Use when user wants to scaffold exercises, create exercise stubs, or set up a new course section. トリガー: 演習スキャフォールド, exercise stub, コースセクション作成, 演習ディレクトリ.
---

# 演習のスキャフォールド

`pnpm ai-hero-cli internal lint` を通過する演習ディレクトリ構造を作成し、`git commit` でコミットします。

## ディレクトリの命名

- **セクション**: `exercises/` 内の `XX-section-name/` (例: `01-retrieval-skill-building`)
- **演習**: セクション内の `XX.YY-exercise-name/` (例: `01.03-retrieval-with-bm25`)
- セクション番号 = `XX`、演習番号 = `XX.YY`
- 名前は dash-case (小文字 + ハイフン)

## 演習のバリアント

各演習には次のサブフォルダのうち最低 1 つが必要です:

- `problem/` - TODO 付きの受講者ワークスペース
- `solution/` - 参照実装
- `explainer/` - 概念的な教材、TODO なし

スタブを作る際は、プランで特に指定がなければ `explainer/` をデフォルトとします。

## 必須ファイル

各サブフォルダ (`problem/`、`solution/`、`explainer/`) には次を満たす `readme.md` が必要です:

- **空でない** (実際のコンテンツが必要。タイトル 1 行でも可)
- リンク切れがない

スタブを作る際は、タイトルと説明を含む最小限の readme を作成します:

```md
# Exercise Title

Description here
```

サブフォルダにコードがある場合は `main.ts` (2 行以上) も必要です。ただしスタブでは readme のみの演習でも問題ありません。

## ワークフロー

1. **プランを解析する** - セクション名、演習名、バリアント種別を抽出する
2. **ディレクトリを作成する** - 各パスに `mkdir -p`
3. **スタブ readme を作成する** - 各バリアントフォルダにタイトル付きの `readme.md` を 1 つ
4. **リントを実行する** - `pnpm ai-hero-cli internal lint` で検証する
5. **エラーを修正する** - リントが通るまで繰り返す

## リントルール概要

リンター (`pnpm ai-hero-cli internal lint`) は次をチェックします:

- 各演習がサブフォルダ (`problem/`、`solution/`、`explainer/`) を持つ
- `problem/`、`explainer/`、`explainer.1/` のうち最低 1 つが存在する
- プライマリサブフォルダに `readme.md` が存在し、空でない
- `.gitkeep` ファイルがない
- `speaker-notes.md` ファイルがない
- readme 内にリンク切れがない
- readme 内に `pnpm run exercise` コマンドがない
- readme のみでない限り、サブフォルダごとに `main.ts` が必要

## 演習の移動・リネーム

演習の番号変更や移動を行う場合:

1. ディレクトリのリネームには `git mv` を使う (`mv` ではない) - git 履歴を保持するため
2. 順序を保つために数値プレフィックスを更新する
3. 移動後にリントを再実行する

例:

```bash
git mv exercises/01-retrieval/01.03-embeddings exercises/01-retrieval/01.04-embeddings
```

## 例: プランからのスタブ作成

次のようなプランがある場合:

```
Section 05: Memory Skill Building
- 05.01 Introduction to Memory
- 05.02 Short-term Memory (explainer + problem + solution)
- 05.03 Long-term Memory
```

作成:

```bash
mkdir -p exercises/05-memory-skill-building/05.01-introduction-to-memory/explainer
mkdir -p exercises/05-memory-skill-building/05.02-short-term-memory/{explainer,problem,solution}
mkdir -p exercises/05-memory-skill-building/05.03-long-term-memory/explainer
```

続いて readme スタブを作成:

```
exercises/05-memory-skill-building/05.01-introduction-to-memory/explainer/readme.md -> "# Introduction to Memory"
exercises/05-memory-skill-building/05.02-short-term-memory/explainer/readme.md -> "# Short-term Memory"
exercises/05-memory-skill-building/05.02-short-term-memory/problem/readme.md -> "# Short-term Memory"
exercises/05-memory-skill-building/05.02-short-term-memory/solution/readme.md -> "# Short-term Memory"
exercises/05-memory-skill-building/05.03-long-term-memory/explainer/readme.md -> "# Long-term Memory"
```
