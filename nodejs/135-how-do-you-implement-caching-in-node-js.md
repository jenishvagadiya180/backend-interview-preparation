# 135. How do you implement caching in Node.js?

Caching stores frequently accessed data temporarily to reduce repeated database or API calls. Local in-memory caches are simple but separate per process. Redis provides a distributed cache shared across application instances. A common cache-aside pattern checks the cache, fetches from the database on a miss, then stores the result with a TTL. Invalidate or update cached entries after relevant writes and avoid caching sensitive data without suitable isolation. Use bounded memory, sensible expiry and mechanisms to prevent cache stampedes for popular keys. HTTP caching and CDNs can also reduce repeated network requests.

## Example

```ts
async function getUser(id: string) {
  const key = 'user:' + id;
  const cached = await redis.get(key);
  if (cached) return JSON.parse(cached);
  const user = await User.findById(id).lean();
  if (user) await redis.set(key, JSON.stringify(user), 'EX', 300);
  return user;
}
```
