# 83. What are the common status codes and their use?

HTTP status codes describe the result of an HTTP request. 1xx codes are informational, 2xx success, 3xx redirection, 4xx client errors and 5xx server errors. Common examples: 200 OK for successful responses; 201 Created for new resources; 204 No Content for successful operations without a body; 301 permanent redirect; 400 invalid input; 401 missing or invalid authentication; 403 insufficient permission; 404 resource not found; 409 conflict; 429 rate limit exceeded; 500 unexpected server error; 502 invalid upstream response; 503 temporarily unavailable; and 504 upstream timeout. Return consistent, meaningful status codes.

## Example

```js
res.status(201).json({ id: createdUser.id });
```
