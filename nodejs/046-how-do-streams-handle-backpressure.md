# 46. How do streams handle backpressure?

Backpressure prevents a faster data producer from overwhelming a slower consumer. A writable stream buffers data up to a configured threshold called highWaterMark. When `write()` returns false, the producer should stop supplying more chunks and wait for the writable stream's `drain` event. A readable stream can pause and resume its flowing mode. Connecting streams using `pipe()` or `pipeline()` automatically manages this coordination. The threshold is not a hard memory limit, especially if a producer ignores backpressure. Handling backpressure makes large file transfers and network responses more memory-efficient and helps the service remain responsive.

## Example

```js
const fs = require('node:fs');
const { pipeline } = require('node:stream/promises');
await pipeline(fs.createReadStream('a.txt'), fs.createWriteStream('b.txt'));
```
