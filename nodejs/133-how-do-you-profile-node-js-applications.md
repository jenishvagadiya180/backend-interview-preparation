# 133. How do you profile Node.js applications?

Profiling measures application behavior to find CPU bottlenecks, excessive memory allocations and slow operations. Node supports CPU profiling using `--cpu-prof` and heap allocation profiling using `--heap-prof`. Analyze the generated profiles with compatible tools such as Chrome DevTools. Flame graphs show where execution time is spent; heap snapshots help identify retained objects. Use `performance.now()` or `perf_hooks` for timing individual operations and monitoring event-loop delay. Reproduce realistic workloads with load-testing tools such as k6 and compare before and after changes. Avoid exposing inspector ports or collecting sensitive profiles unnecessarily in production.

## Example

```bash
node --cpu-prof app.js
node --heap-prof app.js
```
