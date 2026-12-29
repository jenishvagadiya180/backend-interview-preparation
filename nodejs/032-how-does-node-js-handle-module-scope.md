# 32. How does Node.js handle module scope?

Each Node module has its own scope. Variables and functions declared inside a module are local unless deliberately exported or attached to a global object. CommonJS wraps module code in a function receiving `exports`, `require`, `module`, `__filename` and `__dirname`. This wrapper prevents top-level variables from automatically polluting the global scope. ES Modules also create independent lexical module scopes and expose values through `export`. Encapsulation avoids naming conflicts and lets developers hide internal implementation details. It is not a security boundary against arbitrary code executing in the same process. Use explicit exports to define a small public interface.

## Example

```js
// math.cjs
const internal = 10;
module.exports.add = (a, b) => a + b;
// internal is not exported
```
