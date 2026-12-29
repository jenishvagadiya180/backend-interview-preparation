# 93. How do you use Express Router for modular routes?

Express Router creates an independent routing and middleware component. Define routes for a feature in its own file, export the router, and mount it under a prefix on the main Express application. For example, a user router can handle `/` and `/:id`, then be mounted under `/api/users`. Router-specific middleware can enforce authentication or validation only for that feature. This separates application modules and improves readability, testing and maintenance. Organize larger projects into routes, controllers, services and data-access layers rather than putting all business logic into the router itself. Route registration order still matters.

## Example

```js
// routes/users.cjs
const router = require('express').Router();
router.get('/', getUsers);
router.get('/:id', getUser);
module.exports = router;
// app.cjs
// app.use('/api/users', require('./routes/users.cjs'));
```
