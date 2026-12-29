# 57. Difference between fs.readFile and fs.createReadStream

`fs.readFile()` reads the entire file and returns the complete content through a callback or promise. It is convenient for small configuration or text files, but memory usage grows with file size. `fs.createReadStream()` reads and delivers data incrementally in chunks, allowing processing or forwarding before the complete file arrives. Streams support backpressure when connected to a writable destination. This is particularly useful for large video downloads, CSV exports and file copying. Stream error and cleanup handling are important. Prefer `pipeline()` when connecting multiple streams to handle errors and manage resources automatically.

## Example

```js
const fs = require('node:fs');
const { pipeline } = require('node:stream/promises');
await pipeline(fs.createReadStream('large.zip'), fs.createWriteStream('copy.zip'));
```
