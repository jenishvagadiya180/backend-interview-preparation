# 40. What is the output of console.log(1); setTimeout(() => console.log(2), 0); Promise.resolve().then(() => console.log(3)); console.log(4);

The output is **1, 4, 3, 2**. First, the synchronous statement logs 1. Next, setTimeout schedules a timer callback for a future eligible timer phase; it does not run immediately even when the delay is zero. The resolved promise's `.then()` schedules a microtask. The final synchronous console.log prints 4. Once the current JavaScript execution completes, the promise microtask prints 3 before the event loop processes the eligible timer callback, which prints 2. This demonstrates why synchronous statements execute first, followed by relevant microtask processing and then scheduled timer work.

## Example

```js
console.log(1);
setTimeout(() => console.log(2), 0);
Promise.resolve().then(() => console.log(3));
console.log(4);
// 1 4 3 2
```
