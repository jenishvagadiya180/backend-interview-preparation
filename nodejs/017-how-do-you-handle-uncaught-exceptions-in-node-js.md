# 17. How do you handle uncaught exceptions in Node.js?

An uncaught exception is an error that reaches the top level without being handled. Node normally terminates the process because its application state may be inconsistent. Handle expected failures close to their source using callbacks, promises and try/catch. Use `uncaughtExceptionMonitor` to log fatal errors without preventing the standard crash behavior. A dedicated `uncaughtException` handler should perform only limited, synchronous cleanup and terminate rather than continue normal operation. A process manager or container orchestrator can restart the failed application. Unhandled promise rejections also require an explicit policy, and logging listeners must not silently suppress fatal failures.

## Example

```js
process.on('uncaughtExceptionMonitor', (error) => {
  console.error('Fatal error:', error);
});
```
