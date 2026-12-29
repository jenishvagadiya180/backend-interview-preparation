# 144. How do you write unit tests for Node.js apps?

Unit tests verify individual functions or modules in isolation. Choose a framework such as Jest, Mocha, Vitest or the built-in node:test module. Define test cases that provide inputs, execute the function and assert expected outcomes. Cover successful behavior, failures and edge cases. Replace external dependencies such as databases or payment APIs with mocks or injected test doubles so tests are deterministic. Keep tests focused on behavior rather than implementation details. Add the test command to package.json and run it automatically in CI. Integration tests complement unit tests by verifying real component interactions.

## Example

```js
const { test } = require('node:test');
const assert = require('node:assert/strict');
const add = (a, b) => a + b;
test('adds two numbers', () => assert.equal(add(10, 20), 30));
```
