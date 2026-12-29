# 95. How do you serve static files in Express?

Express provides `express.static()` middleware to serve files directly from a public directory, such as HTML, CSS, JavaScript or images. Provide an absolute directory path so the result does not depend on the process working directory. You can mount the middleware under a virtual URL prefix such as `/static`. Static middleware handles file responses without writing an individual route for every file. Configure cache behavior as appropriate. Never expose a directory containing sensitive configuration, private uploads or internal source code. Use authenticated endpoints or signed object-storage URLs for private files instead.

## Example

```js
const path = require('node:path');
app.use('/static', express.static(path.join(__dirname, 'public')));
// public/logo.png is available at /static/logo.png
```
