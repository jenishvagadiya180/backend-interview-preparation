# 4. Explain the difference between process.nextTick(), setImmediate(), and setTimeout()

`process.nextTick()` schedules a callback after the current JavaScript operation, before Node continues processing the event loop. `setImmediate()` schedules a callback in the check phase. `setTimeout()` schedules work after a minimum delay, when the timer becomes eligible. At top level, the order of a zero-delay timeout and an immediate is not guaranteed. When both are scheduled inside an I/O callback, the immediate typically runs first. Recursive next-tick callbacks can starve I/O. Use timers for delays, immediates to yield to the loop, and next-tick only when its specific ordering is required.

## Example

```js
process.nextTick(() => console.log('tick'));
setImmediate(() => console.log('immediate'));
setTimeout(() => console.log('timer'), 0);
```
