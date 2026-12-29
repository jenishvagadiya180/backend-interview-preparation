# 148. How do you write integration tests for Express endpoints?

Integration tests verify that routes, middleware, controllers, services and other selected dependencies work together. Export the Express app separately from the server's listen call, and use Supertest with Jest or another runner to issue HTTP requests against the application. Assert status codes, response bodies, authentication, request validation and failure cases. When testing database integration, use an isolated test database with setup and teardown rather than production data. Clean fixtures between tests, and verify persisted changes for write endpoints. Mock services only when they are outside the intended integration boundary. Close connections and other resources after testing.

## Example

```js
const request = require('supertest');
const app = require('./app');
test('GET /api/users', async () => {
  const res = await request(app).get('/api/users');
  expect(res.status).toBe(200);
  expect(Array.isArray(res.body)).toBe(true);
});
```
