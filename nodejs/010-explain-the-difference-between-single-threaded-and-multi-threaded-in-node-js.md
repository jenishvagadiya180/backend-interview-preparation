# 10. Explain the difference between single-threaded and multi-threaded in Node.js

Node normally executes application JavaScript on a single main thread, using the event loop to coordinate many pending I/O operations. This is efficient for network and database-heavy applications. Internally, Node also uses background threads, including libuv's thread pool. Multi-threaded application code is possible through `worker_threads`; each worker runs JavaScript on its own thread and can communicate by messages or shared memory. Workers are useful for CPU-intensive tasks such as calculations. They are not necessary for typical asynchronous database operations. Clustering is different: it starts separate processes rather than additional JavaScript threads in one process.

## Example

```js
const { Worker } = require('node:worker_threads');
const worker = new Worker('./worker.js');
worker.on('message', console.log);
worker.on('error', console.error);
```
