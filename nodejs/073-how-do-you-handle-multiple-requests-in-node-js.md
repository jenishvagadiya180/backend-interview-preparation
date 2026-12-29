# 73. How do you handle multiple requests in Node.js?

Node handles many requests using its event-driven model and non-blocking I/O. When an incoming request starts an asynchronous database query or network operation, the main JavaScript thread can process other requests instead of waiting. As operations finish, callbacks or promise continuations execute and send responses. This is concurrency rather than simultaneous execution of all JavaScript on the same thread. Avoid blocking synchronous loops in request handlers and use worker threads for CPU-heavy computation. For larger workloads, combine multiple processes or containers with load balancing, connection pools, caching, rate limits and monitoring. Ensure downstream systems can handle the workload.

## Example

```js
app.get('/users', async (req, res, next) => {
  try { res.json(await User.find()); }
  catch (err) { next(err); }
});
```
