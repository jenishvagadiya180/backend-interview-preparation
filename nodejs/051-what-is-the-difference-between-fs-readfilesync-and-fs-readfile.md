# 51. What is the difference between fs.readFileSync and fs.readFile?

`fs.readFileSync()` reads a file synchronously and returns its contents directly. It blocks the calling JavaScript thread until the operation finishes and throws an exception on failure. `fs.readFile()` is asynchronous: it starts the read and invokes an error-first callback when the data is available. While the file operation is pending, Node can handle other requests. Both read the full file into memory. `fs/promises.readFile()` offers a promise-based alternative. Prefer asynchronous reading in backend request handlers and streams for large files. Synchronous reading may be acceptable during small scripts or initial startup.

## Example

```js
const fs = require('node:fs');
const a = fs.readFileSync('data.txt', 'utf8');
fs.readFile('data.txt', 'utf8', (err, data) => {
  if (err) return console.error(err);
  console.log(data);
});
```
