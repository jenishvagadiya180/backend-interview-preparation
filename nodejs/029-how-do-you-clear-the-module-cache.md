# 29. How do you clear the module cache?

To remove a CommonJS module from the cache, delete its resolved filename from `require.cache`. The next call to `require()` normally reevaluates that module. Previously held references to exports remain unchanged, and dependencies may still be cached. This can be useful in special testing or development scenarios, but it can create duplicated singleton objects or event listeners. Clearing all cached modules is usually a poor production strategy. ES Modules have their own cache and do not support clearing it using `require.cache`. Prefer restarting the process or using a test framework's isolated module environment when appropriate.

## Example

```js
const modulePath = require.resolve('./config.cjs');
delete require.cache[modulePath];
const config = require('./config.cjs');
```
