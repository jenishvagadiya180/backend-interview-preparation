# 149. How do you capture unhandled exceptions during tests?

Testing frameworks usually report uncaught exceptions and unhandled promise rejections as failures. Do not install handlers that silently suppress them. For expected errors, use synchronous `toThrow()` assertions or await rejected-promise assertions with `.rejects.toThrow()`. Ensure asynchronous test functions return or await their operations. For unexpected fatal errors, Node's uncaughtExceptionMonitor event can collect diagnostic information without overriding normal crash behavior. To test process termination itself, run the failing program in an isolated child process and assert its exit status. Clean up timers, listeners and connections between tests to prevent late failures.

## Example

```js
test('reports invalid data', () => {
  expect(() => JSON.parse('invalid')).toThrow();
});
test('reports rejection', async () => {
  await expect(Promise.reject(new Error('Failed'))).rejects.toThrow('Failed');
});
```
