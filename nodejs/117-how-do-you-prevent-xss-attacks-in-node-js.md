# 117. How do you prevent XSS attacks in Node.js?

Cross-site scripting occurs when untrusted data is interpreted as executable code by a browser. Use context-appropriate output encoding for HTML, attributes, JavaScript and URLs, and avoid inserting user data into unsafe DOM sinks. If an application accepts rich HTML, sanitize it with an appropriate allowlist-based sanitizer. Helmet can configure Content Security Policy as a defense-in-depth measure to restrict script execution. HttpOnly cookies reduce direct JavaScript access to session values, but do not prevent XSS itself. Validate input, use secure templating defaults and review frontend rendering. Input validation alone is insufficient to prevent XSS.

## Example

```js
const sanitizeHtml = require('sanitize-html');
const safeHtml = sanitizeHtml(userHtml, { allowedTags: ['p', 'strong', 'em'], allowedAttributes: {} });
```
