# 23. What is the difference between require() and import?

`require()` is the CommonJS loader, while `import` declarations are part of ES Modules. `require()` loads modules synchronously and can be called conditionally inside functions. Static `import` declarations are linked before evaluation and must appear at module top level. Dynamic `import()` returns a promise and can be used in both module systems. CommonJS typically exports values through `module.exports`; ESM uses named or default exports. ESM supports top-level await and generally requires complete relative file extensions. Interoperability depends on the module type and runtime behavior. Follow the module system already configured for your project.

## Example

```js
// CommonJS
const fs = require('node:fs');
// ESM
// import fs from 'node:fs';
```
