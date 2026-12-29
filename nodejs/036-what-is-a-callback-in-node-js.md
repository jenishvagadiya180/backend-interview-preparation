# 36. What is a callback in Node.js?

A callback is a function passed to another function to be invoked when needed. Callbacks can execute synchronously, such as an array's map callback, or asynchronously after I/O completes. Node's traditional asynchronous APIs use an error-first callback convention: the first argument contains an error, and later arguments contain the result. This lets code handle completion without blocking the main thread while waiting for I/O. Deeply nesting asynchronous callbacks can make dependency flow and errors difficult to understand. Promises and async/await offer alternatives for organizing asynchronous operations. Always ensure an error is handled before using the result.

## Example

```js
const fs = require('node:fs');
fs.readFile('data.txt', 'utf8', (err, data) => {
  if (err) return console.error(err);
  console.log(data);
});
```
