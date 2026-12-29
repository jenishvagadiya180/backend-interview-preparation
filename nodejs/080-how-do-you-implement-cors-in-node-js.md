# 80. How do you implement CORS in Node.js?

Cross-Origin Resource Sharing lets a server specify whether browser scripts from other origins can access its responses. Configure `Access-Control-Allow-Origin`, allowed methods and headers, and respond to necessary OPTIONS preflight requests. Express's cors package simplifies these headers. Allow trusted frontend origins and enable credentials only when needed; wildcard origins cannot be used for credentialed CORS responses. When dynamically returning an allowed origin, ensure caches vary by origin. CORS is enforced by browsers, not by all HTTP clients, so it does not replace authentication, authorization or CSRF protection.

## Example

```js
const cors = require('cors');
app.use(cors({
  origin: 'https://frontend.example.com',
  methods: ['GET', 'POST', 'PUT', 'DELETE'],
  allowedHeaders: ['Content-Type', 'Authorization']
}));
```
