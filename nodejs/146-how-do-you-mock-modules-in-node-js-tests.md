# 146. How do you mock modules in Node.js tests?

Mocking replaces actual dependencies with controlled test implementations so unit tests do not need real databases, third-party APIs or network services. In Jest, use `jest.mock()` to replace a module, `jest.fn()` to create a mock function and `jest.spyOn()` to observe an existing method. Configure async behavior with mockResolvedValue or mockRejectedValue. Assert returned results and important interactions such as function arguments. Clear or restore mocks between tests where needed to prevent state leakage. Mock external boundaries rather than the business logic being tested, and use integration tests to verify actual dependency behavior.

## Example

```js
const User = require('./userModel');
const { getUser } = require('./userService');
jest.mock('./userModel');
test('fetches user', async () => {
  User.findById.mockResolvedValue({ name: 'John' });
  expect(await getUser(1)).toEqual({ name: 'John' });
  expect(User.findById).toHaveBeenCalledWith(1);
});
```
