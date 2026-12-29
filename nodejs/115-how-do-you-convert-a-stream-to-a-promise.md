# 115. How do you convert a stream to a Promise?

Node's `node:stream/promises` module provides promise-based stream completion APIs. The `pipeline()` function connects streams and returns a promise that fulfills on successful completion or rejects on failure. The `finished()` function waits for a stream to finish, fail or close prematurely; it does not consume an otherwise unused readable stream. These APIs make async/await and try/catch convenient. If the desired result is the complete contents of a small readable stream, use a stream consumer utility or collect chunks with a size limit. Keep large data streaming instead of converting it into one in-memory buffer.

## Example

```js
const fs = require('node:fs');
const { pipeline } = require('node:stream/promises');
await pipeline(fs.createReadStream('a.txt'), fs.createWriteStream('b.txt'));
```
