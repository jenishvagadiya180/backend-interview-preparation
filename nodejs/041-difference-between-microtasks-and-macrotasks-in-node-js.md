# 41. Difference between microtasks and macrotasks in Node.js

Microtasks are scheduled callbacks such as Promise reactions and `queueMicrotask()`. They execute at microtask checkpoints after current JavaScript work, before the event loop continues to other callbacks. Node also has a separate next-tick queue, often drained before promise microtasks in CommonJS execution. Macrotask is a general JavaScript term for work such as timers, I/O and immediates. Node organizes these callbacks into event-loop phases rather than one macrotask queue. Excessive recursive microtasks or next-tick callbacks can delay timers and I/O. Ordering depends on context; for example, top-level ES Module execution differs from typical CommonJS next-tick ordering.

## Example

```js
console.log('start');
setTimeout(() => console.log('timer'), 0);
queueMicrotask(() => console.log('microtask'));
console.log('end');
// start, end, microtask, timer
```
