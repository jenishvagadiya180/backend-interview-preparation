# 99. How do you implement security headers?

Security headers guide browsers in handling responses and help mitigate common web attacks. Express applications can use Helmet middleware to configure several headers, including Content-Security-Policy, X-Content-Type-Options, Referrer-Policy and Strict-Transport-Security. CSP restricts resource loading and script execution, frame restrictions mitigate clickjacking, and HSTS instructs browsers to use HTTPS. Register Helmet before routes and customize settings for trusted scripts, styles and other resources required by the application. Test security policies to avoid breaking legitimate functionality. Headers are defense in depth and do not replace secure authentication, input validation or context-aware output encoding.

## Example

```js
const helmet = require('helmet');
app.use(helmet());
```
