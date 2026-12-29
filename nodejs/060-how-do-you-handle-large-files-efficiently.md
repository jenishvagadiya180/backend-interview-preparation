# 60. How do you handle large files efficiently?

Avoid loading an entire large file into memory using readFile or a single buffer. Use readable and writable streams to process chunks, and connect them using `pipeline()` for automatic backpressure and error cleanup. For large upload requests, use streaming multipart parsing or upload directly to object storage through presigned URLs. Multipart uploads help manage large transfers. Perform CPU-intensive processing such as video encoding in an external process or appropriate worker instead of the request handler. Enforce file limits, validate inputs, clean incomplete files and handle client disconnections. This reduces memory usage and protects server responsiveness during concurrent file transfers.

## Example

```js
const fs = require('node:fs');
const { pipeline } = require('node:stream/promises');
await pipeline(fs.createReadStream('video.mp4'), fs.createWriteStream('copy.mp4'));
```
