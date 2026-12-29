# 8. What is the difference between synchronous and asynchronous functions in Node.js?

A synchronous operation completes before the next statement runs, blocking the calling JavaScript thread while it executes. An asynchronous operation starts work and returns control while waiting for its result. Completion is handled using callbacks, promises or async/await. For example, reading a file synchronously can delay other API requests, while asynchronous file reading allows the server to continue processing requests. Asynchronous does not automatically mean parallel CPU execution: expensive JavaScript still blocks its own thread. Use synchronous methods for suitable small scripts or initialization tasks, and asynchronous I/O APIs for scalable servers.

## Example

```js
const fs = require('node:fs');
fs.readFile('data.txt', 'utf8', (err, data) => {
  if (err) return console.error(err);
  console.log(data);
});
console.log('Reading...');
```
