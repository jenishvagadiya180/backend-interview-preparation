# 12. What is the role of the V8 engine in Node.js?

V8 is Google's open-source JavaScript engine. It parses JavaScript, generates bytecode and uses compilation and optimization techniques such as Just-In-Time compilation to execute code efficiently. It also manages the JavaScript heap through garbage collection. Node.js embeds V8 and adds server-side features through its runtime, native bindings and libuv. V8 executes JavaScript expressions, but Node's APIs provide access to files, HTTP servers, network sockets and the operating system. V8 is therefore the execution engine, not the entire Node.js runtime. Its optimizations improve performance, but expensive JavaScript can still block the event loop.

## Example

`console.log(process.versions.v8)` shows the V8 version used by the running Node process.
