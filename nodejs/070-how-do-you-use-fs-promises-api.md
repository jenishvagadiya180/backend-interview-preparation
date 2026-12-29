# 70. How do you use fs.promises API?

The `fs.promises` API exposes asynchronous file-system methods returning promises. Import it from `node:fs/promises`, or use the promises property on the fs module. The API supports readFile, writeFile, appendFile, mkdir, readdir, rename, stat and unlink, among others. You can use await inside an async function, making file operations easier to read and allowing try/catch to handle rejected operations. Await dependent operations in sequence; only run independent operations concurrently. Although asynchronous I/O does not block while waiting, processing a huge returned file may still use significant resources. For large transfers, consider streams instead.

## Example

```js
const fs = require('node:fs/promises');
async function main() {
  await fs.writeFile('data.txt', 'Hello');
  console.log(await fs.readFile('data.txt', 'utf8'));
}
main().catch(console.error);
```
