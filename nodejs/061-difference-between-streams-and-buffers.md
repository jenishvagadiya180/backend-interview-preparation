# 61. Difference between streams and buffers

A Buffer represents a fixed-size sequence of bytes in memory. It is useful for binary data such as a small file or a received network chunk. A stream is a data flow abstraction that reads, writes or transforms data over time, often using buffers as individual chunks. Reading an entire large file into a buffer consumes memory proportional to its size. Streaming can process data incrementally, reduce memory usage and handle backpressure between producer and consumer. Buffers are useful when the entire data is needed at once; streams are preferred for large files and continuous network data.

## Example

```js
const fs = require('node:fs');
const buffer = Buffer.from('Hello');
const stream = fs.createReadStream('video.mp4');
```
