# 53. How do you handle unhandled promise rejections?

An unhandled rejection occurs when a promise rejects without a timely rejection handler. Prevent it by awaiting promises inside try/catch, returning them to a caller that handles errors, or attaching `.catch()` to them. Node exposes an `unhandledRejection` process event that can help monitor unexpected failures. Adding a listener may change default termination behavior, so do not merely log and ignore fatal failures. Use a deliberate failure policy, bounded cleanup and a process supervisor to restart an unsafe process. Testing and linting for floating promises help identify these problems before production. Handle errors at the operation's natural boundary.

## Example

```js
async function main() {
  await doWork();
}
main().catch(err => {
  console.error(err);
  process.exitCode = 1;
});
```
