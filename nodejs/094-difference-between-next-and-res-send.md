# 94. Difference between next() and res.send()

In Express middleware, `next()` transfers control to the next matching middleware or route handler without sending an HTTP response. `res.send()` sends a response body and ends the HTTP response. Authentication and logging middleware usually call next after their work succeeds. Controllers commonly send the final response. Use `next(error)` to forward an error to error middleware. Returning after sending a response helps avoid accidentally continuing through conditional code. Calling next after sending can cause a later handler to send another response, leading to a headers-already-sent error. Ensure every request ends or continues intentionally.

## Example

```js
app.use((req, res, next) => {
  console.log(req.path);
  next();
});
app.get('/health', (req, res) => res.send('OK'));
```
