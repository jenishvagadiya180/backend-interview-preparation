# 113. How do you handle errors in streams?

Streams report failures through the error event, such as when a source file is missing or a destination cannot be written. Attach error listeners when consuming a standalone stream. When connecting streams, prefer `stream.pipeline()` rather than basic pipe chains because it propagates errors and destroys connected streams on failure. The promise-based pipeline API can be awaited inside try/catch. Handle partial output files and client disconnections appropriately. If HTTP response headers have already been sent or the connection is destroyed, do not attempt another response. Log useful errors without exposing sensitive details.

## Example

```js
const fs = require('node:fs');
const { pipeline } = require('node:stream/promises');
try {
  await pipeline(fs.createReadStream('input.txt'), fs.createWriteStream('output.txt'));
} catch (error) { console.error('Transfer failed', error); }
```
