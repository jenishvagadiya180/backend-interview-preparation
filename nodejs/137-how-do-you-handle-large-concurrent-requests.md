# 137. How do you handle large concurrent requests?

Node handles simultaneous I/O workloads using its event loop, but high concurrency requires protecting downstream resources. Use multiple application instances behind a load balancer, database connection pools, indexed queries and Redis caching. Offload lengthy background work to queues and CPU-intensive tasks to worker pools. Enforce rate limits, request timeouts, bounded concurrency and backpressure so spikes do not exhaust memory or connection limits. Scale based on measurements rather than assumptions. Load-test with k6 or similar tools and monitor p95 latency, error rates, CPU, memory, database performance and event-loop lag. Ensure tests target an authorized non-production environment.

## Example

```js
// k6 load test against a local test server
import http from 'k6/http';
export const options = { vus: 100, duration: '30s' };
export default function () { http.get('http://localhost:3000/health'); }
```
