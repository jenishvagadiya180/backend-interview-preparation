# 101. What are Node.js streams?

Streams are Node.js objects that process data incrementally rather than requiring a complete file or dataset to be stored in memory. The four types are readable, writable, duplex and transform. Readable streams produce data, writable streams consume data, duplex streams support both independently, and transform streams modify data during transfer. They are used for files, HTTP requests and responses, sockets, and compression. Streams can support backpressure, controlling the producer when the consumer is slower. Connect streams with pipeline for robust error propagation and cleanup. Their incremental approach improves memory efficiency for large data transfers.

## Example

```js
const fs = require('node:fs');
fs.createReadStream('input.txt').pipe(fs.createWriteStream('output.txt'));
```
