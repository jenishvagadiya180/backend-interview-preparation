# 130. Difference between child_process and worker_threads

The child_process module creates separate operating-system processes, each with independent memory and process isolation. Methods such as spawn and execFile can run external programs, while fork creates a Node process with an IPC channel. Worker_threads creates threads inside one Node process; each worker has its own V8 isolate but can transfer or share memory using ArrayBuffer or SharedArrayBuffer. Workers usually have lower creation and communication overhead than separate processes and suit CPU-intensive JavaScript. Child processes suit external tools such as FFmpeg and workloads needing stronger isolation. Both require lifecycle, error and resource management.

## Example

```js
const { spawn } = require('node:child_process');
const { Worker } = require('node:worker_threads');
const child = spawn('node', ['child.js']);
const worker = new Worker('./worker.js');
```
