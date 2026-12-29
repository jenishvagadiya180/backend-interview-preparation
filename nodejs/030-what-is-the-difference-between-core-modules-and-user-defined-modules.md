# 30. What is the difference between core modules and user-defined modules?

Core modules are included in Node.js and provide standard runtime capabilities such as file system access, HTTP networking, cryptography, paths and streams. They require no separate npm installation. Examples include `node:fs`, `node:http`, `node:path` and `node:crypto`. User-defined modules are files created by developers to organize application-specific logic. Examples include authentication services, controllers, models and payment utilities. They are imported using local paths and expose functionality through CommonJS or ES Module exports. Third-party packages form another category and are installed through package managers. Keeping custom modules focused and reusable makes testing and maintenance easier.

## Example

```js
const fs = require('node:fs'); // core
const auth = require('./auth.cjs'); // user-defined
```
