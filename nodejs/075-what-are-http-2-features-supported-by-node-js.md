# 75. What are HTTP/2 features supported by Node.js?

Node's built-in `http2` module supports HTTP/2 client and server APIs. HTTP/2 uses binary framing and multiplexing to carry multiple independent request-response streams over one TCP connection. HPACK compresses HTTP headers, and stream-level and connection-level flow control regulates transfer speed. The protocol defines server push, although browser support has largely disappeared, and legacy prioritization support is limited. Secure HTTP/2 commonly uses TLS and ALPN negotiation; cleartext HTTP/2 is available for appropriate environments. HTTP/2 reduces per-request overhead but does not eliminate TCP-level head-of-line blocking. Use it when your clients and deployment infrastructure support it.

## Example

```js
const http2 = require('node:http2');
const server = http2.createServer(); // cleartext HTTP/2 for local testing
server.on('stream', stream => {
  stream.respond({ ':status': 200 });
  stream.end('Hello HTTP/2');
});
server.listen(3000);
```
