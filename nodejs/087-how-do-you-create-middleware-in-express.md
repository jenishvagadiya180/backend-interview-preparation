# 87. How do you create middleware in Express?

Middleware is a function that participates in the request-response cycle. Ordinary middleware receives `req`, `res` and `next`. It can inspect or modify request data, perform validation, enforce authentication or log requests. Call `next()` to continue to the next matching middleware or route; alternatively, send a response to end the cycle. Use `app.use()` to register application-level middleware, optionally with a path, and `router.use()` for router-level middleware. Registration order matters. Forward unexpected errors through `next(error)`. Never forget both next and a response, or the request may remain unfinished.

## Example

```js
function logger(req, res, next) {
  console.log(req.method, req.path);
  next();
}
app.use(logger);
```
