# 43. How do you perform multiple async operations in parallel?

Start independent asynchronous operations without waiting for each one individually, then use `Promise.all()` to await their combined results. The operations can overlap while waiting for network or database I/O, reducing total waiting time. Promise.all preserves the input order in its results and rejects if any input rejects; it does not automatically cancel other operations. If every outcome matters, use `Promise.allSettled()`. For large collections, limit concurrency to avoid exhausting database connections, network sockets or memory. Promise concurrency is not the same as parallel CPU work; worker threads are better for heavy JavaScript computation.

## Example

```ts
const [users, orders, products] = await Promise.all([
  getUsers(), getOrders(), getProducts()
]);
```
