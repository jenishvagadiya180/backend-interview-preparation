# 77. How do you implement routing without a framework?

Use the native `http` module and match requests based on `req.method` and the parsed URL pathname. For simple routes, conditional statements or a map of method-path pairs are sufficient. Use the URL class to separate query parameters from path segments. For dynamic routes, match a pattern and validate extracted parameters. Return appropriate status codes when a route is missing or a method is unsupported. Manual routing also requires manual body parsing, middleware, error handling and response handling. Frameworks such as Express reduce this repetitive work when an API grows.

## Example

```js
const http = require('node:http');
http.createServer((req, res) => {
  const { pathname } = new URL(req.url, 'http://localhost');
  if (req.method === 'GET' && pathname === '/users') {
    res.setHeader('Content-Type', 'application/json');
    return res.end('[]');
  }
  res.statusCode = 404;
  res.end('Not Found');
}).listen(3000);
```
