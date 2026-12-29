# 102. Difference between Readable and Writable streams

A readable stream produces data from a source, such as a file, database cursor or incoming HTTP request. It exposes methods such as read and pipe and emits data and end events. A writable stream receives data and sends it to a destination like a file or HTTP response. It exposes write and end methods and emits drain and finish events. The writable's write return value signals whether the producer should pause. Both stream types usually deal with chunks and help control memory usage. Connect readable and writable streams with pipeline to manage backpressure and errors.

## Example

```js
const fs = require('node:fs');
const { pipeline } = require('node:stream/promises');
await pipeline(fs.createReadStream('a.txt'), fs.createWriteStream('b.txt'));
```
