# 140. How do you use Node.js with a reverse proxy like Nginx?

A reverse proxy receives client requests and forwards them to internal Node servers. Nginx can terminate HTTPS, distribute traffic across instances, serve static files, buffer requests and enforce selected limits. Configure `proxy_pass` to the Node server's internal address and forward required host, client and protocol headers. Configure trusted proxies carefully in Express to avoid trusting spoofed forwarded headers. Keep internal server ports inaccessible from the public network. Add TLS certificates, suitable timeouts, health checks and WebSocket upgrade handling when required. Proxy buffering may need adjustment for SSE or other real-time streaming responses.

## Example

```nginx
server {
  listen 80;
  server_name example.com;
  location / {
    proxy_pass http://127.0.0.1:3000;
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
  }
}
```
