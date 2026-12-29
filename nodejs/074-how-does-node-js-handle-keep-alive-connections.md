# 74. How does Node.js handle keep-alive connections?

HTTP keep-alive allows several requests to reuse an existing TCP connection rather than establishing a new connection every time. HTTP/1.1 connections are generally persistent unless closed. On the server, `keepAliveTimeout` controls the idle waiting time after a response before a connection is closed. On the client, an HTTP agent can keep idle sockets available for reuse with `keepAlive: true`. Reuse reduces connection setup costs and TLS handshake overhead. Configure socket limits and compatible timeouts across clients, proxies and servers. Keep-alive is not a WebSocket connection and does not keep a connection open forever.

## Example

```js
const http = require('node:http');
const server = http.createServer((_, res) => res.end('OK'));
server.keepAliveTimeout = 5000;
const agent = new http.Agent({ keepAlive: true, maxSockets: 50 });
server.listen(3000);
```
