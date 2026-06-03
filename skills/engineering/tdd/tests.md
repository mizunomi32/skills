# Good and Bad Tests

## 良いテスト

**統合スタイル**: 内部部品のモックではなく、実際のインターフェースを通じてテストします。

```typescript
// GOOD: 観測可能な振る舞いをテストする
test("user can checkout with valid cart", async () => {
  const cart = createCart();
  cart.add(product);
  const result = await checkout(cart, paymentMethod);
  expect(result.status).toBe("confirmed");
});
```

特徴:

- ユーザー / 呼び出し側が気にする振る舞いをテストする
- 公開APIのみを使う
- 内部リファクタを生き延びる
- HOWではなくWHATを記述する
- テストごとに論理的アサーション1つ

## 悪いテスト

**実装詳細テスト**: 内部構造に結合しています。

```typescript
// BAD: 実装の詳細をテストしている
test("checkout calls paymentService.process", async () => {
  const mockPayment = jest.mock(paymentService);
  await checkout(cart, payment);
  expect(mockPayment.process).toHaveBeenCalledWith(cart.total);
});
```

危険信号:

- 内部の協調オブジェクトをモックする
- プライベートメソッドをテストする
- 呼び出し回数 / 順序にアサートする
- 振る舞いを変えずにリファクタするとテストが壊れる
- テスト名がWHATではなくHOWを記述する
- インターフェースではなく外部手段で検証する

```typescript
// BAD: 検証のためにインターフェースを迂回している
test("createUser saves to database", async () => {
  await createUser({ name: "Alice" });
  const row = await db.query("SELECT * FROM users WHERE name = ?", ["Alice"]);
  expect(row).toBeDefined();
});

// GOOD: インターフェースを通じて検証している
test("createUser makes user retrievable", async () => {
  const user = await createUser({ name: "Alice" });
  const retrieved = await getUser(user.id);
  expect(retrieved.name).toBe("Alice");
});
```
