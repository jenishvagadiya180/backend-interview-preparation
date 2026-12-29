# 81. How do you handle request timeouts?

Timeouts prevent slow or stuck requests from consuming resources indefinitely. Node's `server.requestTimeout` limits the time to receive an incoming request, while `headersTimeout` limits receiving headers and socket timeouts address inactivity. These are different from application processing deadlines. For external API calls, use an abort signal or a client-library timeout and ensure cancellation is propagated where supported. Set sensible database query timeouts and avoid leaving work running after a client disconnects. Configure consistent timeouts across reverse proxies, services and clients. Log timeouts and handle them using appropriate error responses when possible.

## Example

```js
server.requestTimeout = 10000;
const response = await fetch('https://example.com/api', {
  signal: AbortSignal.timeout(5000)
});
```
