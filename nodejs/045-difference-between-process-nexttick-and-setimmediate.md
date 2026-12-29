# 45. Difference between process.nextTick() and setImmediate()

`process.nextTick()` adds a callback to Node's next-tick queue, which runs after the current JavaScript operation and before progressing with ordinary event-loop phases. `setImmediate()` schedules a callback for the check phase, typically after poll-phase I/O. A next-tick callback scheduled alongside an immediate normally executes first. Recursive next-tick scheduling can starve the event loop and prevent I/O from being processed. SetImmediate is suitable when you want to yield control and schedule more work later. Neither automatically moves CPU-intensive JavaScript onto another thread. Choose a scheduling method based on the ordering and fairness the application needs.

## Example

```js
setImmediate(() => console.log('immediate'));
process.nextTick(() => console.log('tick'));
// tick, immediate
```
