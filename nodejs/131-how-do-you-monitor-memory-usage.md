# 131. How do you monitor memory usage?

Node provides `process.memoryUsage()` to report memory statistics in bytes. `rss` measures resident process memory, `heapTotal` and `heapUsed` represent V8 heap allocation and usage, `external` tracks memory associated with native objects, and `arrayBuffers` tracks ArrayBuffer memory including Buffers. Collect these metrics periodically and observe trends rather than relying on one sample. A continuously growing heap after garbage collection may indicate retained objects, while rising RSS can also reflect native memory or fragmentation. Use heap snapshots, profiling, PM2 or Prometheus with Grafana for investigation and alerts. Set realistic container limits.

## Example

```js
setInterval(() => {
  const { rss, heapUsed } = process.memoryUsage();
  console.log({ rssMB: rss / 1024 ** 2, heapMB: heapUsed / 1024 ** 2 });
}, 5000);
```
