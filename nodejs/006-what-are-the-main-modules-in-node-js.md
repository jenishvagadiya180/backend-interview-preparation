# 6. What are the main modules in Node.js?

Node provides core modules for frequently used runtime operations. `fs` handles files, `http` and `https` create servers and clients, `path` manipulates file paths, `os` exposes system information, `events` provides EventEmitter, `stream` processes data incrementally, `crypto` provides cryptographic operations, and `url` parses URLs. Other useful modules include `net`, `worker_threads`, `child_process`, `zlib` and `util`. Core modules do not need npm installation. Local modules contain application-specific logic, while third-party modules such as Express, Mongoose and BullMQ can be installed using npm. Organizing code into focused modules improves maintainability.

## Example

```js
const path = require('node:path');
console.log(path.join(__dirname, 'data.txt'));
```
