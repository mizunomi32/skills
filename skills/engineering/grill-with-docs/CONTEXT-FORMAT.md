# CONTEXT.md フォーマット

## 構造

```md
# {Context Name}

{One or two sentence description of what this context is and why it exists.}

## Language

**Order**:
{A one or two sentence description of the term}
_Avoid_: Purchase, transaction

**Invoice**:
A request for payment sent to a customer after delivery.
_Avoid_: Bill, payment request

**Customer**:
A person or organization that places orders.
_Avoid_: Client, buyer, account
```

## ルール

- **意見を持つこと。** 同じ概念に複数の語が存在する場合、最良の1つを選び、他は `_Avoid_` の下に列挙します。
- **定義を簡潔に保つこと。** 最大1〜2文。それが何を「する」かではなく、何で「ある」かを定義します。
- **このプロジェクトのコンテキスト固有の用語だけを含めること。** 一般的なプログラミング概念（タイムアウト、エラー型、ユーティリティパターン）は、プロジェクトが多用していても含めません。用語を追加する前に問います。これはこのコンテキスト固有の概念か、それとも一般的なプログラミング概念か? 前者だけが該当します。
- **自然なクラスタが現れたら、用語を小見出しでグループ化すること。** すべての用語が単一のまとまった領域に属するなら、フラットなリストで構いません。

## 単一コンテキスト vs 複数コンテキストのリポジトリ

**単一コンテキスト（ほとんどのリポジトリ）:** リポジトリルートに `CONTEXT.md` が1つ。

**複数コンテキスト:** リポジトリルートの `CONTEXT-MAP.md` が、コンテキストの一覧、それぞれの所在、相互の関係を列挙します:

```md
# Context Map

## Contexts

- [Ordering](./src/ordering/CONTEXT.md) — receives and tracks customer orders
- [Billing](./src/billing/CONTEXT.md) — generates invoices and processes payments
- [Fulfillment](./src/fulfillment/CONTEXT.md) — manages warehouse picking and shipping

## Relationships

- **Ordering → Fulfillment**: Ordering emits `OrderPlaced` events; Fulfillment consumes them to start picking
- **Fulfillment → Billing**: Fulfillment emits `ShipmentDispatched` events; Billing consumes them to generate invoices
- **Ordering ↔ Billing**: Shared types for `CustomerId` and `Money`
```

このスキルはどちらの構造が当てはまるかを推論します:

- `CONTEXT-MAP.md` が存在すれば、それを読んでコンテキストを見つける
- ルートに `CONTEXT.md` だけが存在すれば、単一コンテキスト
- どちらも存在しなければ、最初の用語が解決されたときにルート `CONTEXT.md` を遅延的に作成する

複数のコンテキストが存在する場合、現在の話題がどれに関係するかを推論します。不明確なら質問してください。
