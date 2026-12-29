# 15. What is the difference between Node.js runtime and frameworks like Express or NestJS?

Node.js is the runtime that executes JavaScript outside browsers and supplies core APIs for HTTP, networking and files. Express.js is a lightweight framework that simplifies HTTP routing, middleware and responses on top of Node. NestJS is an application framework that provides a modular architecture, controllers, services, dependency injection and other abstractions, typically using TypeScript. Express gives developers flexibility to define their own project structure; NestJS offers more conventions for larger applications. Both depend on a runtime such as Node.js. You can create a web server using Node's native `http` module without either framework.

## Example

```js
const express = require('express');
const app = express();
app.get('/users', (_, res) => res.json([]));
app.listen(3000);
```
