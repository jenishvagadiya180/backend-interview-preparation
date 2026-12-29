# 98. How do you implement logging middleware?

Logging middleware tracks requests, response status codes, durations and errors to help debug and monitor backend services. Register a middleware early in the Express application, record a start timestamp and observe the response's finish event. Use a structured logging library such as Pino or Winston, or a request-logging tool such as Morgan. Add a request or correlation ID to connect logs across services. Handle abnormal connection closure if needed. Avoid recording passwords, access tokens, sensitive payloads or unnecessary personal data. In production, send structured logs to a centralized system and configure appropriate log levels and retention.

## Example

```js
app.use((req, res, next) => {
  const start = performance.now();
  res.on('finish', () => logger.info({
    method: req.method, path: req.path, status: res.statusCode,
    durationMs: performance.now() - start
  }));
  next();
});
```
