# 129. How do you handle CPU-bound tasks in Node.js?

CPU-bound tasks spend time doing computation, such as large calculations, image transformations or expensive data processing. If executed synchronously on the main JavaScript thread, they block the event loop and delay unrelated requests. Use worker_threads to run CPU-heavy JavaScript in parallel and reuse workers through a bounded pool. Use child_process for external programs or stronger process isolation. A queue like BullMQ is suitable for offloading long-running tasks from HTTP handlers, but heavy computation still needs appropriate worker isolation. Monitor CPU utilization and event-loop delay, and optimize algorithms before adding excessive concurrency.

## Example

```js
const { Worker } = require('node:worker_threads');
const worker = new Worker('./calculation.js');
worker.on('message', console.log);
worker.on('error', console.error);
```
