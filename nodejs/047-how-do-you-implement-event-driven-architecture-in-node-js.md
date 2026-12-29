# 47. How do you implement event-driven architecture in Node.js?

Event-driven architecture separates components by communicating changes through events. For example, after successfully creating an order, the order service publishes an order-created event, and listeners handle notifications, analytics or other follow-up work. Within a Node process, use EventEmitter and register listeners with `on()` before emitting events. EventEmitter listeners run synchronously by default and events are lost when the process stops. For reliable cross-service communication, use a durable message broker or queue such as RabbitMQ, Kafka or BullMQ. Design handlers to be idempotent, handle failures and consider the transactional outbox pattern for important database changes.

## Example

```js
const { EventEmitter } = require('node:events');
const events = new EventEmitter();
events.on('orderCreated', console.log);
events.emit('orderCreated', { id: 101 });
```
