# 86. How does Express.js integrate with Node.js?

Express is a web framework built on Node's HTTP server APIs. It extends request and response objects with convenient methods, organizes routing by HTTP method and path, and supports middleware for cross-cutting tasks such as body parsing, authentication, logging and CORS. Express can be passed to Node's `http.createServer()` as a request listener; calling `app.listen()` creates and starts an HTTP server for you. Express does not replace the Node runtime or its event loop. It reduces repetitive backend code and lets developers focus on controllers, business logic and data access.

## Example

```js
const express = require('express');
const app = express();
app.use(express.json());
app.get('/users', (_, res) => res.json([]));
app.listen(3000);
```
