# 104. What is a Transform stream?

A Transform stream is a special Duplex stream that processes input data and produces output data. It can modify, filter, compress, encrypt or otherwise transform data incrementally. In a custom Transform, implement the transform method, which receives a chunk, encoding and callback. Call the callback with an error or the transformed output when processing finishes. Some transformations need to buffer partial records or use specialized decoding to handle chunk boundaries. Common built-in examples include gzip and gunzip. Every Transform is a Duplex stream, but not every Duplex transforms its input into output.

## Example

```js
const { Transform } = require('node:stream');
const double = new Transform({
  objectMode: true,
  transform(n, _, callback) { callback(null, n * 2); }
});
```
