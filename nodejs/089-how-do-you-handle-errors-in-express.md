# 89. How do you handle errors in Express?

Use centralized Express error-handling middleware with four parameters: `err`, `req`, `res` and `next`. Register it after the routes. Forward errors with `next(error)` from handlers, or use Express 5's automatic forwarding of rejected promises returned by async handlers. Distinguish expected operational failures such as validation errors from unexpected server errors, and return suitable HTTP status codes. Log errors internally, not sensitive stack traces to clients. If headers have already been sent, delegate with `next(err)` instead of attempting another response. Handle unmatched routes separately with a 404 fallback.

## Example

```js
app.use((err, req, res, next) => {
  if (res.headersSent) return next(err);
  console.error(err);
  res.status(500).json({ message: 'Internal server error' });
});
```
