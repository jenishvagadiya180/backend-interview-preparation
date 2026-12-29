# 134. How do you optimize Node.js startup time?

Startup time is the period from process launch until an application is ready to serve requests. Measure initialization stages to identify slow dependencies and setup tasks. Remove unused dependencies, defer nonessential modules and background tasks, and precompile TypeScript when appropriate. Initialize independent services concurrently using Promise.all rather than sequential awaits. Do not mark the application ready until required databases, caches and configuration are available. Avoid unnecessary synchronous file operations or expensive work during startup. A supported module compile cache may help repeated launches. Balance faster initialization against first-request latency and reliable readiness.

## Example

```ts
async function startServer() {
  await Promise.all([connectDatabase(), connectRedis()]);
  app.listen(3000);
}
startServer().catch(console.error);
```
