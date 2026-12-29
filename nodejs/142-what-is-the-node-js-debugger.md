# 142. What is the Node.js debugger?

The Node.js debugger is a built-in tool for examining running JavaScript applications through debugging breakpoints, stack traces, variable inspection and step-by-step execution. The command-line debugger starts using `node inspect app.js`; the inspector protocol also supports graphical tools such as VS Code and Chrome DevTools. Commands such as `cont`, `next`, `step`, `out` and `backtrace` navigate execution and inspect the call stack. A debugger statement can create a deliberate breakpoint. This is useful for finding logical bugs, understanding variable values and tracing control flow. Restrict inspector access to authorized local or secured connections.

## Example

```js
const a = 10;
const b = 20;
debugger;
console.log(a + b);
```
