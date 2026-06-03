# When to Mock

**システム境界** でのみモックします:

- 外部API（決済、メールなど）
- データベース（場合による - テストDBを優先）
- 時刻 / 乱数
- ファイルシステム（場合による）

モックしないもの:

- 自分のクラス / モジュール
- 内部の協調オブジェクト
- 自分が制御しているもの

## モック可能性のための設計

システム境界では、モックしやすいインターフェースを設計します:

**1. 依存性注入を使う**

外部依存を内部で生成するのではなく、渡します:

```typescript
// モックしやすい
function processPayment(order, paymentClient) {
  return paymentClient.charge(order.total);
}

// モックしにくい
function processPayment(order) {
  const client = new StripeClient(process.env.STRIPE_KEY);
  return client.charge(order.total);
}
```

**2. 汎用フェッチャーよりSDKスタイルのインターフェースを好む**

条件ロジックを持つ1つの汎用関数ではなく、各外部操作ごとに固有の関数を作ります:

```typescript
// GOOD: 各関数が独立してモック可能
const api = {
  getUser: (id) => fetch(`/users/${id}`),
  getOrders: (userId) => fetch(`/users/${userId}/orders`),
  createOrder: (data) => fetch('/orders', { method: 'POST', body: data }),
};

// BAD: モックにモック内部の条件ロジックが必要
const api = {
  fetch: (endpoint, options) => fetch(endpoint, options),
};
```

SDKアプローチが意味するもの:
- 各モックが1つの固有の形を返す
- テストセットアップに条件ロジックがない
- テストがどのエンドポイントを動かすか見やすい
- エンドポイントごとの型安全性
