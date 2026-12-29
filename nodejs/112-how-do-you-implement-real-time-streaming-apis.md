# 112. How do you implement real-time streaming APIs?

Real-time streaming APIs deliver updates as they become available rather than requiring repeated polling. Server-Sent Events provide a one-way persistent HTTP response for notifications, progress updates or AI token streaming. WebSockets provide full-duplex messaging for chat and interactive applications. HTTP streams work well for large data transfers. SSE uses `text/event-stream` and messages separated by two newline characters. Ensure proxy buffering is disabled where necessary, send heartbeats when appropriate, handle backpressure and clean up resources on disconnection. Authenticate connections and limit concurrent subscriptions. For distributed systems, Redis Pub/Sub or another broker can distribute live events.

## Example

```js
app.get('/stream', (req, res) => {
  res.setHeader('Content-Type', 'text/event-stream');
  res.setHeader('Cache-Control', 'no-cache');
  res.flushHeaders();
  const timer = setInterval(() => {
    if (!res.write(`data: ${Date.now()}\n\n`)) clearInterval(timer);
  }, 1000);
  res.on('close', () => clearInterval(timer));
});
```
