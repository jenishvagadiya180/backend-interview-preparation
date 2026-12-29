# 110. How do you stream data from a database to HTTP response?

Use a database cursor or streaming query to fetch records in batches instead of loading the whole result set. For MongoDB with Mongoose, `.lean().cursor()` exposes incremental documents. Transform documents into an output format such as NDJSON or CSV, and pipe them into the HTTP response using pipeline. Set the correct Content-Type before sending bytes. This reduces memory use for large reports and allows clients to receive data earlier. Apply authorization and exclude sensitive fields. Handle cursor errors, client disconnections and cleanup; once response data has been sent, a JSON error response may no longer be possible.

## Example

```js
const { Transform } = require('node:stream');
const { pipeline } = require('node:stream/promises');
res.type('application/x-ndjson');
await pipeline(User.find().select('name').lean().cursor(), new Transform({
  writableObjectMode: true,
  transform(doc, _, cb) { cb(null, JSON.stringify(doc) + '\n'); }
}), res);
```
