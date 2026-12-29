# 88. Difference between application-level and router-level middleware

Application-level middleware is registered on an Express application with `app.use()` or application route methods. It applies to matching application paths and is useful for global tasks such as logging, body parsing and CORS. Router-level middleware is registered on an `express.Router()` instance with `router.use()` or router methods. It applies within that mounted router, making it suitable for module-specific authentication, permissions or validation. Both use the same middleware pattern and execute according to registration order. Use router-level middleware to keep large projects modular and application-level middleware for shared requirements.

## Example

```js
app.use(logger);
const adminRouter = require('express').Router();
adminRouter.use(authenticate, requireAdmin);
adminRouter.get('/users', getUsers);
app.use('/admin', adminRouter);
```
