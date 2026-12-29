# 126. How do you scale Node.js applications horizontally?

Horizontal scaling runs multiple instances of an application rather than increasing the resources of a single instance. Place a load balancer such as Nginx or a cloud load balancer in front of multiple Node processes or containers. Keep API instances stateless and store shared sessions, cache and job state in appropriate shared systems such as Redis. Use health checks, rolling deployments and autoscaling based on load. WebSocket applications may require connection-aware routing and cross-instance messaging. Tune total database connection counts across all instances. Horizontal scaling improves capacity and availability when dependencies and workload are designed to scale as well.

## Example

Example: Client → Nginx → three Node containers → shared PostgreSQL and Redis.
