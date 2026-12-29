# 82. How do you implement rate limiting?

Rate limiting restricts how many requests a client can make during a time window. In Express, use express-rate-limit to configure a window and maximum request count. Requests above the limit normally receive HTTP 429. Apply tighter limits to login, OTP and password-reset endpoints than ordinary read APIs. For multiple backend instances, use Redis or another shared store so limits are enforced across servers. Configure trusted proxy settings correctly before relying on client IPs. Rate limiting helps reduce abuse and protects resources, but it does not replace authentication, authorization or capacity management.

## Example

```js
const { rateLimit } = require('express-rate-limit');
app.use(rateLimit({ windowMs: 60000, limit: 100 }));
```
