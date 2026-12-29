# 3. What is the event loop in Node.js?

The event loop coordinates asynchronous work and executes ready callbacks when JavaScript can run them. Node starts operations such as timers, database requests or file reads and can continue other work while waiting. The loop has phases including timers, pending callbacks, poll, check and close callbacks. Promise microtasks and next-tick callbacks are processed at appropriate checkpoints. Synchronous code executes first; callbacks execute later. A zero-delay timer does not execute immediately. The event loop is supported by libuv, and long-running synchronous JavaScript blocks it, hurting responsiveness for every request handled by that process.

## Example

```js
console.log('Start');
setTimeout(() => console.log('Timer'), 0);
console.log('End');
// Start, End, Timer
```
