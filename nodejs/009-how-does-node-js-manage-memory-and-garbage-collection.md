# 9. How does Node.js manage memory and garbage collection?

Node.js relies on the V8 engine to allocate JavaScript objects and automatically reclaim unreachable objects through garbage collection. V8 uses generations: recently created objects usually begin in the young generation, while surviving objects may move to the old generation. Collection algorithms identify reachable objects and reclaim or compact unused memory. Garbage collection is not immediate when an object loses its last reference. A memory leak occurs when unnecessary references remain, such as unbounded caches, listeners and timers. Monitor heap usage over time and compare heap snapshots. Buffers and native allocations can also contribute to resident memory outside the JavaScript heap.

## Example

`console.log(process.memoryUsage())` reports heap, RSS and external memory.
