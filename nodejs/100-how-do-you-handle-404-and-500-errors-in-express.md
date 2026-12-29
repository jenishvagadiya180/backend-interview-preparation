# 100. How do you handle 404 and 500 errors in Express?

A 404 means no matching resource was found. Place a normal fallback middleware after all routes to return a 404 for unmatched URLs. A 500 represents an unexpected server-side failure. Register four-argument error middleware after routes and the fallback, and forward errors using `next(error)` or supported rejected-promise handling. Return a generic message for unexpected failures while logging internal diagnostic details. Preserve status codes for known operational errors rather than treating all failures as 500. If response headers were already sent, delegate to the next error handler. Express does not automatically treat every unmatched route as a thrown error.

## Example

```js
app.use((req, res) => res.status(404).json({ message: 'Not found' }));
app.use((err, req, res, next) => {
  if (res.headersSent) return next(err);
  console.error(err);
  res.status(500).json({ message: 'Internal server error' });
});
```
