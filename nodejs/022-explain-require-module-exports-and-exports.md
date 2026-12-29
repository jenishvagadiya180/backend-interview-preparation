# 22. Explain require(), module.exports, and exports

These are CommonJS features for importing and exporting modules. `require()` loads a module and returns its exported value. `module.exports` defines the value available to other modules, which can be an object, function, class or another value. `exports` initially references the same object as `module.exports`, so adding a property with `exports.add = add` works. Reassigning `exports` alone does not replace `module.exports` because it only changes a local reference. Use `module.exports` to replace the complete exported value. This pattern lets developers organize reusable utilities, controllers and services in separate files.

## Example

```js
// math.cjs
exports.add = (a, b) => a + b;
// app.cjs
const { add } = require('./math.cjs');
console.log(add(10, 20));
```
