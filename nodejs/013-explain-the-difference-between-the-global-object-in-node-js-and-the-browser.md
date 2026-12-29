# 13. Explain the difference between the global object in Node.js and the browser

The global object exposes values and functions available across a JavaScript environment. In Node.js it can be accessed through `global` or `globalThis`. In a browser window it is accessible through `window` or `globalThis`. Node provides server-related globals such as `process` and `Buffer`; browsers provide `document`, `window` and browser-specific APIs. CommonJS variables including `__dirname` and `require` are module-scoped, not true globals. Top-level declarations in modules do not automatically become global object properties. Prefer `globalThis` when you need a portable reference, and avoid placing application state on globals unnecessarily because it can complicate testing and memory management.

## Example

```js
console.log(globalThis === global); // true in Node.js
```
