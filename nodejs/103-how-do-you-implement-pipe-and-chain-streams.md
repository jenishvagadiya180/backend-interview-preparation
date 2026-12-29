# 103. How do you implement pipe and chain streams?

`pipe()` connects a readable stream to a writable stream, passing chunks and managing backpressure automatically. You can chain a readable source through one or more transform streams and finally into a writable destination. For example, read a file, compress it using gzip and write compressed bytes to another file. Each component has a focused task without requiring the entire data in memory. A plain pipe chain requires explicit error handling and cleanup across streams. In production, prefer `stream.pipeline()` or its promises version to handle error propagation, stream destruction and completion.

## Example

```js
const fs = require('node:fs');
const zlib = require('node:zlib');
const { pipeline } = require('node:stream/promises');
await pipeline(fs.createReadStream('input.txt'), zlib.createGzip(), fs.createWriteStream('output.gz'));
```
