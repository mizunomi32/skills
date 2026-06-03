---
name: setup-pre-commit
description: lint-staged (Prettier)、型チェック、テストを含む Husky の pre-commit フックを現在のリポジトリにセットアップします。pre-commit フックを追加したい、Husky をセットアップしたい、lint-staged を設定したい、コミット時のフォーマット/型チェック/テストを追加したい場合に使用します。Use when user wants to add pre-commit hooks, set up Husky, configure lint-staged, or add commit-time formatting/typechecking/testing. トリガー: pre-commit, Husky, lint-staged, コミットフック, コミット時フォーマット.
---

# Pre-Commit フックのセットアップ

## セットアップ内容

- **Husky** pre-commit フック
- ステージ済みの全ファイルに Prettier を実行する **lint-staged**
- **Prettier** 設定 (なければ作成)
- pre-commit フック内の **typecheck** と **test** スクリプト

## 手順

### 1. パッケージマネージャを検出する

`package-lock.json` (npm)、`pnpm-lock.yaml` (pnpm)、`yarn.lock` (yarn)、`bun.lockb` (bun) を確認します。存在するものを使用します。不明な場合は npm をデフォルトとします。

### 2. 依存関係をインストールする

devDependencies としてインストールします:

```
husky lint-staged prettier
```

### 3. Husky を初期化する

```bash
npx husky init
```

これで `.husky/` ディレクトリが作成され、package.json に `prepare: "husky"` が追加されます。

### 4. `.husky/pre-commit` を作成する

次のファイルを書き込みます (Husky v9+ では shebang 不要):

```
npx lint-staged
npm run typecheck
npm run test
```

**適応**: `npm` を検出したパッケージマネージャに置き換えます。リポジトリの package.json に `typecheck` や `test` スクリプトがない場合は、その行を省略してユーザーに伝えます。

### 5. `.lintstagedrc` を作成する

```json
{
  "*": "prettier --ignore-unknown --write"
}
```

### 6. `.prettierrc` を作成する (なければ)

Prettier 設定が存在しない場合のみ作成します。次のデフォルトを使用します:

```json
{
  "useTabs": false,
  "tabWidth": 2,
  "printWidth": 80,
  "singleQuote": false,
  "trailingComma": "es5",
  "semi": true,
  "arrowParens": "always"
}
```

### 7. 検証する

- [ ] `.husky/pre-commit` が存在し、実行可能である
- [ ] `.lintstagedrc` が存在する
- [ ] package.json の `prepare` スクリプトが `"husky"` である
- [ ] `prettier` 設定が存在する
- [ ] `npx lint-staged` を実行して動作を確認する

### 8. コミットする

変更・作成した全ファイルをステージし、メッセージ `Add pre-commit hooks (husky + lint-staged + prettier)` でコミットします。

これにより新しい pre-commit フックが実行され、すべてが正しく動作するかの良いスモークテストになります。

## 補足

- Husky v9+ はフックファイルに shebang を必要としません
- `prettier --ignore-unknown` は Prettier が解析できないファイル (画像など) をスキップします
- pre-commit はまず lint-staged (高速、ステージ済みのみ) を実行し、続いて完全な typecheck とテストを実行します
