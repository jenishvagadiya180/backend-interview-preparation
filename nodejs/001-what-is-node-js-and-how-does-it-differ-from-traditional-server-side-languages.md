# 1. What is Node.js and how does it differ from traditional server-side languages?

Node.js is an open-source, cross-platform runtime that executes JavaScript outside a browser. It uses Google's V8 engine and provides APIs for networking, files, processes and asynchronous I/O. Its event-driven model lets a single main JavaScript thread coordinate many concurrent I/O operations. Traditional server platforms may use a thread-per-request model, but modern Java, Python and PHP frameworks can also support asynchronous I/O. Node.js is especially useful for REST APIs, chat applications and network services. CPU-heavy JavaScript can block the event loop, so use worker threads or separate processes for expensive computation.

## Example

`node app.js` runs JavaScript on the server.
