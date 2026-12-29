# 54. How do you implement graceful shutdown with async tasks?

Graceful shutdown lets an application stop safely without unnecessarily interrupting active work. Listen for SIGTERM and SIGINT, mark the instance unready, stop accepting new HTTP requests and stop consuming new background jobs. Wait for active requests and jobs to finish within a deadline, then close database and Redis connections. For BullMQ, close workers before their required connections. Handle persistent WebSocket connections separately. Guard against repeated signals and implement a forced-exit timeout so shutdown cannot hang forever. Use a supervisor to restart the application when appropriate, and configure the container termination grace period to fit the cleanup deadline.

## Example

```js
process.once('SIGTERM', async () => {
  const deadline = setTimeout(() => process.exit(1), 10000);
  try {
    await new Promise(resolve => server.close(resolve));
    await worker.close();
    await redis.quit();
    clearTimeout(deadline);
  } catch (error) { console.error(error); }
});
```
