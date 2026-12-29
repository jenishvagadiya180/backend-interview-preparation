# 108. How do you compress and decompress streams using zlib?

The built-in zlib module provides Transform streams for compression and decompression. Connect a readable source through `createGzip()` to produce compressed bytes and into a writable destination. Use `createGunzip()` to decompress gzip data. Other supported formats include deflate/inflate and Brotli. Compression reduces storage and network usage for suitable data, but already compressed media may gain little. Use pipeline to propagate errors, manage backpressure and clean up streams. Compression consumes CPU, so monitor workload and enforce decompressed-size limits for untrusted input to protect against excessively expanding files.

## Example

```js
const fs = require('node:fs');
const zlib = require('node:zlib');
const { pipeline } = require('node:stream/promises');
await pipeline(fs.createReadStream('a.txt'), zlib.createGzip(), fs.createWriteStream('a.gz'));
await pipeline(fs.createReadStream('a.gz'), zlib.createGunzip(), fs.createWriteStream('restored.txt'));
```
