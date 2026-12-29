# 121. How do you implement HTTPS in Node.js?

HTTPS protects HTTP communication through TLS. Node's built-in https module can create a TLS-enabled server with a private key and certificate. Obtain a trusted certificate for production, protect the private key and configure certificate renewal. Use appropriate TLS settings and redirect plain HTTP to HTTPS where appropriate. A common deployment uses Nginx or a cloud load balancer to terminate TLS and forward traffic to an internal Node port; protect the internal network too. Configure Express proxy trust carefully when relying on forwarded protocol information for secure cookies or redirects. HTTPS provides encryption, integrity and server authentication.

## Example

```js
const https = require('node:https');
const fs = require('node:fs');
https.createServer({ key: fs.readFileSync('key.pem'), cert: fs.readFileSync('cert.pem') }, app).listen(8443);
```
