# 68. How do you delete files asynchronously?

Use `fs.unlink()` to remove a file asynchronously. The callback receives an error if deletion fails, such as when a file is missing or permissions are insufficient. `node:fs/promises.unlink()` returns a promise and works with async/await. If you want deletion to be idempotent, handle ENOENT explicitly instead of swallowing every error. For directories or directory trees, use `fs.rm()` with appropriate options and be cautious with recursive deletion. Validate and constrain paths derived from external input to avoid deleting files outside the intended storage location. Asynchronous deletion avoids blocking the main thread while waiting for filesystem operations.

## Example

```js
const fs = require('node:fs/promises');
async function removeFile(path) {
  try { await fs.unlink(path); }
  catch (err) { if (err.code !== 'ENOENT') throw err; }
}
```
