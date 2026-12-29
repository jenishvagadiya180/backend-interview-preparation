# 85. Difference between HTTP and WebSocket connections

HTTP uses a request-response model where clients initiate requests and servers return responses. Connections may be reused, and HTTP streams can deliver data over time. WebSocket establishes a persistent full-duplex connection that allows both client and server to send messages independently. It usually begins with an HTTP upgrade handshake, then uses WebSocket frames with lower overhead per message. HTTP suits REST APIs and general resource access; WebSocket suits chat, presence and interactive live updates. Secure WebSocket uses wss. Implement authentication, heartbeat, disconnection cleanup and backpressure for long-lived connections.

## Example

Example: use HTTP to fetch message history and WebSocket to receive new messages and typing indicators.
