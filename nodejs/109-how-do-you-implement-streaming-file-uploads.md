# 109. How do you implement streaming file uploads?

Streaming uploads receive file bytes gradually and forward them to disk or object storage without buffering the entire file in memory. For raw binary uploads, the incoming HTTP request is a readable stream. For multipart forms, use streaming parsers such as Busboy or Multer's disk storage. Connect the file stream to the destination with pipeline, and apply byte limits, authentication, actual-content validation and safe generated filenames. Remove partial files on failure or client disconnect. For very large uploads, direct-to-object-storage multipart uploads reduce API server bandwidth and memory usage. Stream errors may terminate the HTTP connection before a JSON error can be sent.

## Example

```js
const fs = require('node:fs');
const { pipeline } = require('node:stream/promises');
// Raw binary body; add authentication, size checks and cleanup in production.
await pipeline(req, fs.createWriteStream(safeUploadPath, { flags: 'wx' }));
```
