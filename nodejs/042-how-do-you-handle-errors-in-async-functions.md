# 42. How do you handle errors in async functions?

An async function returns a promise, and any thrown exception or rejected awaited promise causes that promise to reject unless caught. Use try/catch around awaited operations to handle expected failures, and use finally to release resources where needed. Alternatively, attach `.catch()` to the returned promise. In Express, pass errors to centralized error-handling middleware with `next(error)`; Express 5 also forwards rejected promises returned by handlers. Do not forget to await or return promises that may reject. Log relevant context without private details and respond with meaningful status codes. Avoid silently swallowing errors.

## Example

```ts
async function getUser(id: string) {
  try { return await User.findById(id); }
  catch (error) { throw error; }
}
getUser('123').catch(console.error);
```
