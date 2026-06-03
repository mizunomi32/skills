---
name: obsidian-vault
description: Obsidian vault 内のノートを検索・作成・管理する。wikilink とインデックスノートを扱う。ユーザーが Obsidian でノートを検索・作成・整理したいときに使う。Search, create, and manage notes in the Obsidian vault with wikilinks and index notes. トリガー: Obsidian, ノート検索, ノート作成, wikilink, vault, index note。
---

# Obsidian Vault

## Vault の場所

`/mnt/d/Obsidian Vault/AI Research/`

ほぼルート直下のフラット構成です。

## 命名規則

- **インデックスノート**: 関連トピックを集約する（例: `Ralph Wiggum Index.md`, `Skills Index.md`, `RAG Index.md`）
- すべてのノート名は **Title Case**
- 整理用のフォルダは作らない。代わりにリンクとインデックスノートを使う

## リンク

- Obsidian の `[[wikilinks]]` 構文を使う: `[[Note Title]]`
- ノートは末尾に依存先・関連ノートへのリンクを記載する
- インデックスノートは `[[wikilinks]]` のリストのみで構成する

## ワークフロー

### ノートを検索する

```bash
# ファイル名で検索
find "/mnt/d/Obsidian Vault/AI Research/" -name "*.md" | grep -i "keyword"

# 内容で検索
grep -rl "keyword" "/mnt/d/Obsidian Vault/AI Research/" --include="*.md"
```

または Grep/Glob ツールを vault パスに対して直接使います。

### 新しいノートを作成する

1. ファイル名は **Title Case** を使う
2. 内容を学習の単位として記述する（vault のルールに従う）
3. 末尾に関連ノートへの `[[wikilinks]]` を追加する
4. 連番シーケンスの一部であれば、階層的な採番スキームを使う

### 関連ノートを見つける

vault 全体で `[[Note Title]]` を検索し、バックリンクを見つけます:

```bash
grep -rl "\\[\\[Note Title\\]\\]" "/mnt/d/Obsidian Vault/AI Research/"
```

### インデックスノートを見つける

```bash
find "/mnt/d/Obsidian Vault/AI Research/" -name "*Index*"
```
