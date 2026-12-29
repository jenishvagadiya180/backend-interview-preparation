# 58. How do you watch a file or directory for changes?

Node's `fs.watch()` monitors files or directories through operating-system change notifications where available. Its callback receives an event type, usually change or rename, and a filename that may be null. The returned watcher can be closed when no longer required. `fs.watchFile()` instead polls file metadata and passes current and previous statistics to a callback; stop it with `fs.unwatchFile()`. Watch behavior varies across platforms and filesystems, and events may be duplicated or missed. For critical workflows, verify the filesystem state instead of relying on every event. Use watchers for development reloads or configuration updates.

## Example

```js
const fs = require('node:fs');
const watcher = fs.watch('./uploads', (event, file) => {
  console.log(event, file);
});
// watcher.close() when no longer needed
```
