# 59. How do you create directories programmatically?

Use Node's `fs.mkdir()` to create a directory asynchronously. Its callback reports errors, such as EEXIST when the directory already exists without recursive mode. The `{ recursive: true }` option creates missing parent directories and succeeds if the target directory already exists. The promise-based version is available from `node:fs/promises`, and `mkdirSync()` provides blocking behavior. Specify a creation mode if needed, bearing in mind that operating-system permissions and umask can affect it. Handle invalid paths and permissions errors properly. This is useful for log directories, uploads and generated temporary resources.

## Example

```js
const fs = require('node:fs/promises');
async function createDir() {
  await fs.mkdir('uploads/images/profile', { recursive: true });
}
createDir().catch(console.error);
```
