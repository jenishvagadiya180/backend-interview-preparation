# 67. How do you handle file permissions in Node.js?

Node's fs module can manage file permissions. On Unix-like systems, modes use read (4), write (2) and execute (1) bits for owner, group and others. For example, `0o600` allows only the owner to read and write, while `0o644` allows others to read. Use `chmod()` to change existing permissions, `stat()` to inspect metadata, and a `mode` option to set permissions when creating a file. Umask may restrict creation modes. `access()` can check accessibility, but conditions may change before actual use, so handle errors directly. Prefer least privilege and avoid world-writable files.

## Example

```js
const fs = require('node:fs/promises');
await fs.writeFile('private.txt', 'example', { mode: 0o600, flag: 'wx' });
await fs.chmod('private.txt', 0o600);
```
