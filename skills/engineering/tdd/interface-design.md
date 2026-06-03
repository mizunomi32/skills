# Interface Design for Testability

良いインターフェースはテストを自然にします:

1. **依存を受け取り、生成しない**

   ```typescript
   // テストしやすい
   function processOrder(order, paymentGateway) {}

   // テストしにくい
   function processOrder(order) {
     const gateway = new StripeGateway();
   }
   ```

2. **結果を返し、副作用を生まない**

   ```typescript
   // テストしやすい
   function calculateDiscount(cart): Discount {}

   // テストしにくい
   function applyDiscount(cart): void {
     cart.total -= discount;
   }
   ```

3. **表面積を小さく**
   - メソッドが少ない = 必要なテストが少ない
   - パラメータが少ない = テストのセットアップが単純
