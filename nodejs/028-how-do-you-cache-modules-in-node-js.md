# 28. How do you cache modules in Node.js?

Node automatically caches CommonJS modules after loading them. The cache is indexed by resolved filename. Requiring the same resolved module again normally returns its cached exports rather than reevaluating the module. This avoids repeated initialization and means mutable exported objects may be shared within one process. `require.cache` exposes CommonJS cache entries, while `require.resolve()` helps identify the key. ES Modules also have a separate loader cache that is not managed by `require.cache`. Module caching differs from application data caching in Redis. Avoid relying on module-scoped mutable state across separate worker processes.

## Example

```js
const first = require('./math.cjs');
const second = require('./math.cjs');
console.log(first === second); // true
```
