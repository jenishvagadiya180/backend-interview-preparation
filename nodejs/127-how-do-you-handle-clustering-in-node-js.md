# 127. How do you handle clustering in Node.js?

Clustering uses multiple Node.js worker processes to serve traffic on a shared port and utilize multiple CPU cores. The primary process creates workers using `cluster.fork()`. Each has its own JavaScript heap and event loop, and incoming connections can be distributed among them. Monitor worker exits and restart unexpected failures with backoff, while avoiding restarts during intentional shutdown. Because worker memory is independent, use shared storage for sessions and cross-worker coordination. Cluster mode is useful on a single machine. In container environments, running separate replicas behind a load balancer is often preferred.

## Example

```js
const cluster = require('node:cluster');
const { availableParallelism } = require('node:os');
if (cluster.isPrimary) {
  for (let i = 0; i < availableParallelism(); i++) cluster.fork();
} else {
  require('./server.cjs');
}
```
