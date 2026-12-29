# 7. Difference between Node.js and JavaScript in the browser

JavaScript is a language; Node.js and browsers are environments that run it. Browser JavaScript primarily handles web interfaces and can access the DOM through `document` and browser APIs. Node.js is used for backend APIs, networking, file processing, scripts and database access. It exposes APIs such as `process`, `Buffer`, `fs` and `http`, and does not provide the browser DOM by default. Browsers restrict system file access for security. Both environments support common JavaScript syntax, promises and ES modules. Node also supports CommonJS, and both provide `globalThis` as a standard reference to the global object.

## Example

Browser: `document.querySelector('h1')`. Node: `require('node:fs').readFile(...)`.
