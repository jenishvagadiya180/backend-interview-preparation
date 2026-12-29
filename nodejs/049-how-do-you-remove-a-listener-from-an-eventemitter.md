# 49. How do you remove a listener from an EventEmitter?

Use `emitter.off(eventName, listener)` or its alias `removeListener()` to unregister an event listener. Pass the exact same function reference that was originally registered. Creating a new anonymous function with identical code does not remove the original listener because its reference is different. If the same listener was registered several times, removing it once removes one registration. `removeAllListeners(eventName)` removes all listeners for that event but should be used carefully when other components own listeners. `once()` automatically unregisters its listener after the first call. Cleaning up listeners prevents unnecessary callbacks and possible memory leaks.

## Example

```js
const { EventEmitter } = require('node:events');
const emitter = new EventEmitter();
const handler = (msg) => console.log(msg);
emitter.on('message', handler);
emitter.off('message', handler);
```
