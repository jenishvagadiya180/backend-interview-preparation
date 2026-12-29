# 25. How do you import only specific functions from a module?

In CommonJS, use object destructuring to extract specific properties from a module's exported object. In ES Modules, use named imports corresponding to named exports. Both approaches make the dependencies used by a file clear and keep code clean. Importing only selected functions does not necessarily mean Node loads or evaluates only those functions; the module itself usually executes according to its module system. Bundlers may remove unused code when tree-shaking is possible, but native module loading is different. Choose named exports for reusable functions when working in an ESM project.

## Example

```js
// CommonJS
const { readFile } = require('node:fs/promises');
// ES Module
// import { readFile } from 'node:fs/promises';
```
