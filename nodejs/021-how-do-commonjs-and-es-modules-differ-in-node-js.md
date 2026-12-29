# 21. How do CommonJS and ES Modules differ in Node.js?

CommonJS and ES Modules are two module systems. CommonJS imports with `require()` and exports with `module.exports`; it traditionally loads modules synchronously. ES Modules use standard JavaScript `import` and `export`, with static module linking and support for top-level await and asynchronous dynamic `import()`. Explicitly use `.cjs` or set `type: commonjs` for CommonJS, and `.mjs` or `type: module` for ESM. Relative ESM imports generally require file extensions. Both systems cache evaluated modules, but interoperability has specific rules. ESM is a good choice for new projects when dependencies and tooling support it.

## Example

```js
// CommonJS: const { add } = require('./math.cjs');
// ES module: import { add } from './math.mjs';
```
