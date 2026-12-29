# 39. How does async/await work in Node.js?

`async/await` is syntax built on promises that makes asynchronous code easier to understand. An async function always returns a promise, even if it returns an ordinary value. Await pauses the execution of the surrounding async function until the awaited value settles; it does not block the main thread while pending asynchronous I/O completes. If the promise rejects, await throws, allowing try/catch to handle the failure. Awaiting independent tasks one at a time can waste time, so use `Promise.all()` when concurrency is appropriate. CPU-intensive synchronous code still blocks its thread even inside an async function.

## Example

```ts
async function getData() {
  const [users, orders] = await Promise.all([getUsers(), getOrders()]);
  return { users, orders };
}
```
