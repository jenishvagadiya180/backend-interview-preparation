# 5. How does Node.js handle I/O operations?

Node uses asynchronous, non-blocking I/O to let applications do useful work while operations are pending. Network I/O generally relies on operating-system readiness mechanisms, while many asynchronous file-system operations use libuv's thread pool. For example, after starting a file read, Node can execute other JavaScript instead of waiting for the disk. When the operation completes, its callback or promise continuation handles the result. Synchronous methods such as `readFileSync()` block the calling JavaScript thread. Asynchronous methods are generally preferable in request handlers, although processing very large results can still consume CPU and memory.

## Example

```js
const fs = require('node:fs/promises');
async function read() {
  return await fs.readFile('data.txt', 'utf8');
}
```
