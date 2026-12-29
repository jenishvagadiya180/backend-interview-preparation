# 63. What is a readable stream, writable stream, duplex stream?

A readable stream supplies data, such as a file read stream or an incoming HTTP request. A writable stream receives data, such as a file write stream or an outgoing HTTP response. A duplex stream supports both reading and writing independently; a TCP socket is a common example. A transform stream is a special duplex stream that processes input into output, such as gzip compression. Readable streams can emit data and end events, whereas writable streams expose write, end, drain and finish. Together these stream types support efficient incremental data processing and automatic backpressure when connected correctly.

## Example

```js
const fs = require('node:fs');
const source = fs.createReadStream('a.txt');
const destination = fs.createWriteStream('b.txt');
source.pipe(destination);
```
