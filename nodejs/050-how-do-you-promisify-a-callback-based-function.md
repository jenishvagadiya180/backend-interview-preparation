# 50. How do you promisify a callback-based function?

Promisification converts a callback-based API into a function returning a promise so it can be used with async/await. Node provides `util.promisify()` for functions following the standard error-first callback pattern, where the final argument is a callback accepting `(error, result)`. If the callback receives an error, the promise rejects; otherwise it fulfills with the result. Methods that depend on `this` may require binding the correct object before promisification. Some nonstandard APIs need a custom promise wrapper. Prefer native promise-based APIs, such as `node:fs/promises`, when available rather than wrapping them again.

## Example

```js
const { promisify } = require('node:util');
const fs = require('node:fs');
const readFile = promisify(fs.readFile);
readFile('data.txt', 'utf8').then(console.log).catch(console.error);
```
