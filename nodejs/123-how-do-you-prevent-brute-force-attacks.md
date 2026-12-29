# 123. How do you prevent brute-force attacks?

Brute-force attacks repeatedly attempt credentials or verification codes. Limit login and OTP attempts using both account-based and IP-based rules, preferably with distributed Redis storage for multiple instances. Use progressive delays, temporary lockouts with abuse-resistant recovery, and multi-factor authentication. Password hashing with an appropriate work factor reduces offline guessing effectiveness if hashes are stolen. Use generic authentication failure messages to avoid revealing account existence. Monitor failed-login patterns and alert on suspicious behavior. Rate limiting should be applied carefully behind proxies and should not permanently lock legitimate users out based solely on an attacker's actions.

## Example

```js
const { rateLimit } = require('express-rate-limit');
app.post('/login', rateLimit({ windowMs: 15 * 60 * 1000, limit: 5 }), loginController);
```
