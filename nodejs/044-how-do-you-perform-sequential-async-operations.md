# 44. How do you perform sequential async operations?

Use sequential asynchronous operations when one task depends on the result of another, or when you must preserve a specific processing order. With async/await, await the first operation before starting the next. Promise chaining is another option: return each promise from a `.then()` callback, so the next step waits for it. If an awaited operation throws or rejects, execution moves to the surrounding catch block and later steps are skipped unless recovery is implemented. Use sequential execution for dependent database operations and transactions; choose concurrent operations only when they are independent and safe to overlap.

## Example

```ts
async function createOrder(userId: string) {
  const user = await getUser(userId);
  const order = await saveOrder(user.id);
  await notifyUser(order);
  return order;
}
```
