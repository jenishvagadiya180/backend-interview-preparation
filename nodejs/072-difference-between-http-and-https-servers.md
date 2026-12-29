# 72. Difference between HTTP and HTTPS servers

HTTP is a protocol for transferring requests and responses between clients and servers. HTTPS uses HTTP over TLS to encrypt data in transit, authenticate the server through certificates and protect message integrity. The default HTTP port is 80, while HTTPS uses 443. Node provides `node:http` and `node:https` modules for creating servers. An HTTPS server needs a TLS certificate and private key, with a trusted certificate for normal production browser access. In production, a reverse proxy such as Nginx can handle TLS termination and certificate renewal. Use HTTPS for production APIs, especially when transferring authorization credentials or sensitive information.

## Example

```js
const https = require('node:https');
const fs = require('node:fs');
https.createServer({ key: fs.readFileSync('key.pem'), cert: fs.readFileSync('cert.pem') },
  (_, res) => res.end('Secure')).listen(8443);
```
