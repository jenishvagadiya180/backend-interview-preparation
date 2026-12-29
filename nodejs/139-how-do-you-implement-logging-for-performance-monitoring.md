# 139. How do you implement logging for performance monitoring?

Performance logging records response times, status codes, error rates and operation durations to help identify bottlenecks. In Express, capture a start time in middleware and log elapsed time when the response finishes. Use a structured logger like Pino or Winston for machine-readable fields, including method, route, status and request ID. Measure database queries, external API calls and queue execution separately. Avoid expensive synchronous logging in hot paths and never record sensitive credentials. Combine logs with metrics and tracing in a centralized monitoring system. Use percentile latency and error rates to track performance under load.

## Example

```js
app.use((req, res, next) => {
  const t = performance.now();
  res.on('finish', () => logger.info({
    path: req.path, status: res.statusCode, durationMs: performance.now() - t
  }));
  next();
});
```
