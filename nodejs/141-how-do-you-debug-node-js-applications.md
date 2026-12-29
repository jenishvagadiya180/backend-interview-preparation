# 141. How do you debug Node.js applications?

Debugging identifies and fixes unexpected behavior or errors. Start by reproducing the issue and inspecting stack traces, structured logs and input data. Node's inspector supports breakpoints, step-by-step execution and variable inspection through VS Code or Chrome DevTools. Start with `node --inspect app.js`, or use `--inspect-brk` to pause before the app begins. The `debugger` statement pauses execution when debugging is attached. Use source maps for TypeScript and isolated test data to reproduce issues safely. Debugging tools can expose process internals, so never publicly expose the inspector port, and avoid debugging directly on production unless carefully controlled.

## Example

```bash
node --inspect-brk app.js
# Attach using VS Code or chrome://inspect
```
