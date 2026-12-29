# 52. What is the difference between synchronous and asynchronous fs operations?

Synchronous file-system methods execute a file operation before returning control to JavaScript. Examples include readFileSync, writeFileSync and unlinkSync. They block the calling thread and can delay other requests. Asynchronous methods start the operation and return control while it is pending; Node handles completion using callbacks or promises. Examples include readFile, writeFile and unlink. Many async file operations use libuv's thread pool. Both types require appropriate error handling. Async I/O is generally preferred for servers, whereas synchronous operations may be acceptable for simple command-line scripts or startup tasks where blocking is intentional.

## Example

```js
const fs = require('node:fs/promises');
async function save() {
  await fs.writeFile('data.txt', 'Hello');
}
save().catch(console.error);
```
