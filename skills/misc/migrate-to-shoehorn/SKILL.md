---
name: migrate-to-shoehorn
description: テストファイルを `as` 型アサーションから @total-typescript/shoehorn へ移行します。ユーザーが shoehorn に言及した、テスト内の `as` を置き換えたい、部分的なテストデータが必要な場合に使用します。Use when user mentions shoehorn, wants to replace `as` in tests, or needs partial test data. トリガー: shoehorn, as アサーション置き換え, 部分テストデータ, fromPartial, fromAny.
---

# Shoehorn への移行

## なぜ shoehorn か

`shoehorn` を使うと、TypeScript の型を満たしたままテスト内で部分的なデータを渡せます。`as` アサーションを型安全な代替手段に置き換えます。

**テストコード専用です。** 本番コードでは shoehorn を絶対に使わないでください。

テスト内で `as` を使う問題点:

- 使わないよう習慣づけられている
- ターゲット型を手動で指定しなければならない
- 意図的に不正なデータを渡すには二重の `as` (`as unknown as Type`) が必要

## インストール

```bash
npm i @total-typescript/shoehorn
```

## 移行パターン

### 必要なプロパティが少ない大きなオブジェクト

Before:

```ts
type Request = {
  body: { id: string };
  headers: Record<string, string>;
  cookies: Record<string, string>;
  // ...20 more properties
};

it("gets user by id", () => {
  // Only care about body.id but must fake entire Request
  getUser({
    body: { id: "123" },
    headers: {},
    cookies: {},
    // ...fake all 20 properties
  });
});
```

After:

```ts
import { fromPartial } from "@total-typescript/shoehorn";

it("gets user by id", () => {
  getUser(
    fromPartial({
      body: { id: "123" },
    }),
  );
});
```

### `as Type` → `fromPartial()`

Before:

```ts
getUser({ body: { id: "123" } } as Request);
```

After:

```ts
import { fromPartial } from "@total-typescript/shoehorn";

getUser(fromPartial({ body: { id: "123" } }));
```

### `as unknown as Type` → `fromAny()`

Before:

```ts
getUser({ body: { id: 123 } } as unknown as Request); // wrong type on purpose
```

After:

```ts
import { fromAny } from "@total-typescript/shoehorn";

getUser(fromAny({ body: { id: 123 } }));
```

## どれを使うか

| 関数            | ユースケース                                       |
| --------------- | -------------------------------------------------- |
| `fromPartial()` | 型チェックを通る部分データを渡す                   |
| `fromAny()`     | 意図的に不正なデータを渡す (自動補完は維持)        |
| `fromExact()`   | 完全なオブジェクトを強制する (後で fromPartial に置換) |

## ワークフロー

1. **要件のヒアリング** - ユーザーに確認します:
   - 問題を引き起こす `as` アサーションがあるのはどのテストファイルか?
   - 一部のプロパティだけが重要な大きなオブジェクトを扱っているか?
   - エラーテスト用に意図的に不正なデータを渡す必要があるか?

2. **インストールと移行**:
   - [ ] インストール: `npm i @total-typescript/shoehorn`
   - [ ] `as` アサーションを含むテストファイルを探す: `grep -r " as [A-Z]" --include="*.test.ts" --include="*.spec.ts"`
   - [ ] `as Type` を `fromPartial()` に置き換える
   - [ ] `as unknown as Type` を `fromAny()` に置き換える
   - [ ] `@total-typescript/shoehorn` から import を追加する
   - [ ] 型チェックを実行して検証する
