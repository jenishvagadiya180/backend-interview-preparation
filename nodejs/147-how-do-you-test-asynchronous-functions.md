# 147. How do you test asynchronous functions?

Asynchronous tests must wait for the operation's completion before finishing. In promise-based code, mark the test function async and await the result, or return the promise to the test runner. Use Jest's resolves and rejects assertions to test fulfilled and rejected promises. For callback APIs, call the framework's completion callback with any error. Avoid mixing callback completion with returned promises. Use fake timers for timer-based behavior and mock external dependencies for isolated unit tests. Cover timeouts and errors as well as successes. Missing await or return can make a failing asynchronous assertion occur after the test already passed.

## Example

```js
test('returns user', async () => {
  await expect(getUser(1)).resolves.toMatchObject({ id: 1 });
});
test('rejects invalid user', async () => {
  await expect(getUser(null)).rejects.toThrow();
});
```
