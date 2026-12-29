# 62. How do you pipe streams together?

The readable stream's `pipe()` method sends its data to a writable stream and automatically manages backpressure. Because a transform stream is both readable and writable, you can chain several streams to perform operations such as compression before writing to a destination. Simple pipe chains require careful error handling for each stream. In production, `stream.pipeline()` is generally preferable because it propagates errors and destroys connected streams on failure. The promise-based pipeline API works naturally with async/await. Streaming is efficient for large files because the entire data does not need to be held in memory.

## Example

```js
const fs = require('node:fs');
const zlib = require('node:zlib');
const { pipeline } = require('node:stream/promises');
await pipeline(fs.createReadStream('input.txt'), zlib.createGzip(), fs.createWriteStream('input.gz'));
```
