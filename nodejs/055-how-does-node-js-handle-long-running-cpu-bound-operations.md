# 55. How does Node.js handle long-running CPU-bound operations?

CPU-bound tasks spend significant time performing calculations rather than waiting for external I/O. Long synchronous JavaScript operations block the event loop, delaying other requests. Node can execute CPU-intensive JavaScript in worker threads, which have their own event loops. A bounded worker pool avoids the cost of creating a thread for every request. Child processes provide stronger isolation or can run external tools such as FFmpeg. Job queues such as BullMQ can move long tasks out of HTTP request handling, but their consumers still need suitable concurrency and CPU isolation. Optimize algorithms and monitor event-loop delay to identify bottlenecks.

## Example

```js
const { Worker } = require('node:worker_threads');
const worker = new Worker('./heavy-task.js');
worker.on('message', console.log);
worker.on('error', console.error);
```
