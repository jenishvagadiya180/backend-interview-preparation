# 31. Explain __dirname and __filename in Node.js

In CommonJS, `__dirname` contains the absolute path of the directory that holds the current module, while `__filename` contains the absolute path of the module file itself. They are provided through the CommonJS module wrapper, not ordinary global variables. These values are useful when building paths to resources, such as uploads or templates, because they do not depend on the process's working directory. `process.cwd()` instead represents the directory from which the process is operating. ES Modules do not provide these CommonJS variables by default; use `import.meta.url` with `fileURLToPath()` and `path.dirname()` for equivalent paths.

## Example

```js
const path = require('node:path');
console.log(__filename, __dirname);
const file = path.join(__dirname, 'data.txt');
```
