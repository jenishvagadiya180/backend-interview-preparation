# 143. How do you use console.time() and console.timeEnd() for profiling?

`console.time(label)` begins a named timer, and `console.timeEnd(label)` stops it and prints the elapsed time. The label must match, and `console.timeLog(label)` reports the elapsed time without stopping the timer. These methods are useful for quickly measuring database calls, external requests or computational functions. When multiple operations run concurrently, avoid reusing the same timer label because their measurements can interfere. Use a finally block to end timing even if an operation fails. For production monitoring, prefer per-operation timestamps with performance.now, structured logs and latency distributions instead of relying only on console output.

## Example

```js
console.time('dbQuery');
try {
  await User.find();
} finally {
  console.timeEnd('dbQuery');
}
```
