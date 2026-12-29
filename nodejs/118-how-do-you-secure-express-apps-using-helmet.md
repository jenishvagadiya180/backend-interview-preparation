# 118. How do you secure Express apps using helmet?

Helmet is middleware that configures HTTP response headers to reduce common browser security risks. Its options include Content Security Policy, frame restrictions, MIME-sniffing protection, referrer policy and HTTP Strict Transport Security. Register it before routes so responses receive those protections. Customize the content policy according to the application's trusted resource origins and test it against legitimate functionality. HTTPS and correct reverse-proxy configuration remain important. Helmet is not an authentication system, vulnerability scanner or complete protection against all attacks. Combine it with input validation, safe output rendering, rate limiting, secure cookies and authorization.

## Example

```js
const helmet = require('helmet');
app.use(helmet());
```
