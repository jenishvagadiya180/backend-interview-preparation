# 2. How does Node.js handle concurrency?

Node.js handles concurrency through its event loop and non-blocking I/O. When a request starts a database query, Node can continue serving other requests while the database works. The operating system handles many network operations; libuv's thread pool handles certain file-system, DNS and cryptographic operations. When work completes, callbacks or promise continuations become ready to run. JavaScript usually executes on a single main thread, so concurrency does not mean every JavaScript task runs simultaneously. For actual parallel JavaScript CPU work, use worker threads. Avoid long synchronous functions because they delay all requests on that event loop.

## Example

`await Promise.all([getUsers(), getOrders()])` allows independent I/O operations to overlap.
