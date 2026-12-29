# 11. How does Node.js handle exceptions and errors?

Node handles synchronous exceptions with `try/catch`, asynchronous callback errors using error-first callbacks, and promise rejections with `.catch()` or `try/catch` around `await`. In Express, centralized error middleware receives errors using `next(error)` and returns an appropriate HTTP response. Operational errors such as invalid input or temporary database failures should be handled explicitly. Unexpected programming errors should be logged and investigated. Fatal uncaught exceptions may leave application state inconsistent, so avoid continuing normal operation. Use bounded cleanup and a supervisor to restart the process. Never return stack traces or sensitive details to clients in production.

## Example

```ts
async function getUser(id: string) {
  try { return await User.findById(id); }
  catch (error) { console.error(error); throw error; }
}
```
