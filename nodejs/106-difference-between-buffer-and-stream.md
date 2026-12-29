# 106. Difference between buffer and stream

A Buffer is a sequence of bytes held in memory, useful for storing binary data or a small file. A stream is an abstraction for reading, writing or transforming data incrementally over time. Streams often deliver Buffers as chunks. Holding an entire large file as a buffer can consume substantial memory, whereas a suitably implemented stream controls buffering and supports backpressure. Streams can start delivering data before the source is fully read. Use buffers when you need a small complete block of bytes, and streams for large or continuous data, such as video downloads and file transfers.

## Example

```js
const fs = require('node:fs');
const buffer = Buffer.from('Hello');
const readable = fs.createReadStream('large.mp4');
```
