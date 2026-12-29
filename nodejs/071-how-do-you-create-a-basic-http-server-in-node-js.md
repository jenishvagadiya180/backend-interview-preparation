# 71. How do you create a basic HTTP server in Node.js?

Node's built-in `http` module allows you to create an HTTP server without Express or another framework. Call `http.createServer()` with a request listener receiving `req` and `res`. The request object contains the HTTP method, URL, headers and incoming body stream. The response object lets you set status codes and headers and send data. Use `res.end()` to finish the response and `server.listen()` to start listening on a port. For routing, inspect the method and parsed pathname. Frameworks like Express provide convenient routing and middleware, but build on the same basic HTTP server model.

## Example

```js
const http = require('node:http');
http.createServer((req, res) => {
  res.writeHead(200, { 'Content-Type': 'text/plain' });
  res.end('Hello Node.js');
}).listen(3000);
```
