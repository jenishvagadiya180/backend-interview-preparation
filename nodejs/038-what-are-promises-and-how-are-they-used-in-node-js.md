# 38. What are Promises and how are they used in Node.js?

A Promise represents the eventual result of an asynchronous operation. It has three possible states: pending, fulfilled or rejected. A fulfilled promise contains a result; a rejected promise contains a reason for failure. `.then()` handles fulfillment, `.catch()` handles rejection and `.finally()` runs after settlement. Promises are widely used in database operations, API requests and file-system methods. Async/await simplifies working with promises. `Promise.all()` waits for all inputs to fulfill but rejects when one fails, while `Promise.allSettled()` waits for every input to settle. Always handle rejected promises to avoid unexpected process failures.

## Example

```js
const fs = require('node:fs/promises');
fs.readFile('data.txt', 'utf8').then(console.log).catch(console.error);
```
