# Out-of-Scope ナレッジベース

リポジトリ内の `.out-of-scope/` ディレクトリは、却下された機能要望の永続的な記録を保存します。2つの目的があります。

1. **組織の記憶** — なぜ機能が却下されたか。issueがクローズされても理由が失われないようにする
2. **重複排除** — 過去の却下に一致する新しいissueが来たとき、再び議論する代わりに過去の決定を表面化できる

## ディレクトリ構造

```
.out-of-scope/
├── dark-mode.md
├── plugin-system.md
└── graphql-api.md
```

issueごとではなく **概念** ごとに1ファイルです。同じものを要望する複数のissueは、1つのファイルにまとめます。

## ファイル形式

ファイルは、リラックスした読みやすいスタイルで書きます。データベースのエントリというより、短い設計ドキュメントのように。段落、コードサンプル、例を使って、初めて目にする人にも理由が明確で有用になるようにします。

```markdown
# Dark Mode

This project does not support dark mode or user-facing theming.

## Why this is out of scope

The rendering pipeline assumes a single color palette defined in
`ThemeConfig`. Supporting multiple themes would require:

- A theme context provider wrapping the entire component tree
- Per-component theme-aware style resolution
- A persistence layer for user theme preferences

This is a significant architectural change that doesn't align with the
project's focus on content authoring. Theming is a concern for downstream
consumers who embed or redistribute the output.

```ts
// The current ThemeConfig interface is not designed for runtime switching:
interface ThemeConfig {
  colors: ColorPalette; // single palette, resolved at build time
  fonts: FontStack;
}
```

## Prior requests

- #42 — "Add dark mode support"
- #87 — "Night theme for accessibility"
- #134 — "Dark theme option"
```

### ファイルの命名

概念を表す、短く説明的なkebab-case名を使います: `dark-mode.md`、`plugin-system.md`、`graphql-api.md`。ディレクトリを眺めた人が、ファイルを開かずとも何が却下されたか分かる程度に認識しやすい名前にします。

### 理由の書き方

理由は中身のあるものにします。「望まない」ではなく、なぜか。良い理由は次を参照します。

- プロジェクトのスコープや哲学（"This project focuses on X; theming is a downstream concern"）
- 技術的制約（"Supporting this would require Y, which conflicts with our Z architecture"）
- 戦略的決定（"We chose to use A instead of B because..."）

理由は耐久性のあるものにします。一時的な事情（"we're too busy right now"）の参照は避けます。それらは本当の却下ではなく、先送りです。

## いつ `.out-of-scope/` をチェックするか

トリアージ中（ステップ1: コンテキストを集める）に、`.out-of-scope/` 内の全ファイルを読みます。新しいissueを評価するとき:

- リクエストが既存のout-of-scope概念に一致するか確認する
- 一致はキーワードではなく概念の類似性で判断する — "night theme" は `dark-mode.md` に一致する
- 一致したら、メンテナーに表面化させる: "This is similar to `.out-of-scope/dark-mode.md` — we rejected this before because [reason]. Do you still feel the same way?"

メンテナーは次のいずれかを取れます。

- **Confirm** — 新しいissueを既存ファイルの "Prior requests" リストに追加し、クローズする
- **Reconsider** — out-of-scopeファイルを削除または更新し、issueは通常のトリアージへ進む
- **Disagree** — issueは関連するが別物。通常のトリアージへ進む

## いつ `.out-of-scope/` に書くか

**enhancement**（バグではなく）が `wontfix` として却下されたときだけです。フロー:

1. メンテナーが機能要望をスコープ外と判断する
2. 一致する `.out-of-scope/` ファイルがすでに存在するか確認する
3. ある場合: 新しいissueを "Prior requests" リストに追加する
4. ない場合: 概念名、決定、理由、最初のprior requestを含む新しいファイルを作成する
5. 決定を説明し `.out-of-scope/` ファイルに言及するコメントをissueに投稿する
6. `wontfix` ラベルを付けてissueをクローズする

## out-of-scopeファイルの更新・削除

メンテナーが過去に却下した概念について考えを変えた場合:

- `.out-of-scope/` ファイルを削除する
- スキルが古いissueを再オープンする必要はない。それらは歴史的記録である
- 再考のきっかけとなった新しいissueは、通常のトリアージへ進む
