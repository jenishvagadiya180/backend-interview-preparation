# 37. Explain callback hell and how to avoid it

Callback hell occurs when several dependent asynchronous operations are nested inside callbacks, creating a difficult-to-read pyramid of code. Error handling may be repeated, and it becomes difficult to follow control flow. Reduce nesting by extracting named functions or converting callback-based APIs to promises. Promise chaining with `.then()` and `.catch()` allows sequential steps without deep nesting. `async/await` is often clearer because dependent asynchronous operations look like ordinary sequential code. Handle failures with try/catch and run independent operations concurrently when appropriate. Do not convert already promise-based APIs unnecessarily; prefer native promise interfaces when available.

## Example

```ts
async function processOrder(id: string) {
  const user = await getUser(id);
  const orders = await getOrders(user.id);
  await sendEmail(orders);
}
```
