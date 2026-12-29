# 136. How do you handle slow clients and avoid blocking?

Slow clients can keep connections open and consume buffers, sockets and memory. Node's non-blocking I/O prevents ordinary waiting from blocking JavaScript, but resource usage must still be controlled. Use streams with backpressure for large responses, and configure appropriate header, request and idle timeouts. Enforce body-size limits, concurrency limits and rate limits. A reverse proxy such as Nginx can buffer certain requests or responses to reduce slow-client impact on the application. Clean up active streams and cancel unnecessary work on disconnection when possible. Monitor open connections and memory to detect overload.

## Example

```js
const { pipeline } = require('node:stream/promises');
const fs = require('node:fs');
await pipeline(fs.createReadStream('large-file.zip'), res);
```
