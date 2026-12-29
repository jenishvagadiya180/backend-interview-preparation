# 56. How do you read and write files in Node.js?

The built-in `fs` module provides APIs for reading, creating, overwriting, appending and deleting files. Use `readFile()` to read an entire file, `writeFile()` to create or replace its contents, and `appendFile()` to add content. The callback versions accept error-first callbacks, while `node:fs/promises` provides promise-based APIs for async/await. Specify an encoding such as UTF-8 for text; the default result of reading a binary file is a Buffer. Use streams for large files and avoid synchronous operations during request handling. Always handle missing files, permissions errors and other I/O failures.

## Example

```js
const fs = require('node:fs/promises');
async function main() {
  await fs.writeFile('data.txt', 'Hello');
  await fs.appendFile('data.txt', ' Node.js');
  console.log(await fs.readFile('data.txt', 'utf8'));
}
main().catch(console.error);
```
