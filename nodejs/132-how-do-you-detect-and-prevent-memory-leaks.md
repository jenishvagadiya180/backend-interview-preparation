# 132. How do you detect and prevent memory leaks?

A memory leak occurs when data that is no longer needed remains allocated, often because unwanted references make objects reachable. Common causes include unbounded caches, forgotten event listeners or timers, accumulated arrays and unclosed resources. Monitor heap and RSS over time under realistic load. Compare heap snapshots to identify growing object types and retaining references. Use TTLs and size bounds for caches, unregister listeners, clear intervals, close connections and free temporary resources. Heap snapshots can be expensive and contain sensitive data, so collect and store them carefully. Confirm fixes with repeated load tests and memory measurements.

## Example

```ts
const timer = setInterval(doWork, 1000);
// When the component shuts down:
clearInterval(timer);
emitter.off('message', handler);
```
