# 48. Explain EventEmitter and its use cases

EventEmitter is a built-in class in `node:events` that implements event-driven communication within a Node.js process. `on()` registers a listener, `emit()` triggers an event with optional arguments, `once()` registers a listener for one emission, and `off()` removes a listener. Listeners normally run synchronously in registration order. EventEmitter is used in many Node APIs including streams and network sockets, and for internal notifications or application events. It is not a durable queue: an emitted event is not stored for later processing. Handle error events appropriately and remove unused listeners to prevent resource leaks.

## Example

```js
const { EventEmitter } = require('node:events');
const emitter = new EventEmitter();
emitter.once('registered', user => console.log(user.name));
emitter.emit('registered', { name: 'John' });
```
