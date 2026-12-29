# 145. What is Mocha/Chai/Jest and how do you use them with Node.js?

Mocha is a flexible JavaScript test runner that organizes and executes tests. Chai is an assertion library often paired with Mocha, providing readable assertions such as expect and assert. Jest is a more integrated testing framework that includes a runner, assertions, mocking and coverage support. Install the chosen tools as development dependencies, create test files, and run the configured test command. Mocha with Chai is useful for teams that prefer separate tools and flexibility. Jest is convenient when a built-in set of testing features is preferred. Always test meaningful behavior and failure paths.

## Example

```js
// Jest example
 test('adds values', () => {
  expect(10 + 20).toBe(30);
});
// Run: npx jest
```
