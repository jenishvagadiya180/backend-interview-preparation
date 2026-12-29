# 128. What is the cluster module?

The built-in `node:cluster` module lets a primary Node.js process launch multiple worker processes, typically to use several CPU cores for an HTTP server. Workers can listen on a shared server port and communicate with the primary using inter-process communication. Each worker has independent memory, its own V8 instance and event loop. The module provides `isPrimary`, `isWorker`, `fork()` and lifecycle events such as exit. Clustering distributes connections but does not automatically share application state. It is different from worker_threads, which creates threads inside a single process. Use shared data stores and suitable monitoring when clustering production applications.

## Example

```js
const cluster = require('node:cluster');
if (cluster.isPrimary) {
  cluster.fork();
  cluster.fork();
} else {
  require('./server.cjs');
}
```
