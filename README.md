# Backend Interview Preparation

My backend interview preparation notes

## Question index

<!-- questions:start -->
### Node.js

#### Node.js Fundamentals (Q1–15)

- [1. What is Node.js and how does it differ from traditional server-side languages?](nodejs/001-what-is-node-js-and-how-does-it-differ-from-traditional-server-side-languages.md)
- [2. How does Node.js handle concurrency?](nodejs/002-how-does-node-js-handle-concurrency.md)
- [3. What is the event loop in Node.js?](nodejs/003-what-is-the-event-loop-in-node-js.md)
- [4. Explain the difference between process.nextTick(), setImmediate(), and setTimeout()](nodejs/004-explain-the-difference-between-process-nexttick-setimmediate-and-settimeout.md)
- [5. How does Node.js handle I/O operations?](nodejs/005-how-does-node-js-handle-i-o-operations.md)
- [6. What are the main modules in Node.js?](nodejs/006-what-are-the-main-modules-in-node-js.md)
- [7. Difference between Node.js and JavaScript in the browser](nodejs/007-difference-between-node-js-and-javascript-in-the-browser.md)
- [8. What is the difference between synchronous and asynchronous functions in Node.js?](nodejs/008-what-is-the-difference-between-synchronous-and-asynchronous-functions-in-node-js.md)
- [9. How does Node.js manage memory and garbage collection?](nodejs/009-how-does-node-js-manage-memory-and-garbage-collection.md)
- [10. Explain the difference between single-threaded and multi-threaded in Node.js](nodejs/010-explain-the-difference-between-single-threaded-and-multi-threaded-in-node-js.md)
- [11. How does Node.js handle exceptions and errors?](nodejs/011-how-does-node-js-handle-exceptions-and-errors.md)
- [12. What is the role of the V8 engine in Node.js?](nodejs/012-what-is-the-role-of-the-v8-engine-in-node-js.md)
- [13. Explain the difference between the global object in Node.js and the browser](nodejs/013-explain-the-difference-between-the-global-object-in-node-js-and-the-browser.md)
- [14. What are the advantages of using Node.js?](nodejs/014-what-are-the-advantages-of-using-node-js.md)
- [15. What is the difference between Node.js runtime and frameworks like Express or NestJS?](nodejs/015-what-is-the-difference-between-node-js-runtime-and-frameworks-like-express-or-nestjs.md)

#### Configuration, Modules & npm (Q16–35)

- [16. Explain process.env and how environment variables are used in Node.js](nodejs/016-explain-process-env-and-how-environment-variables-are-used-in-node-js.md)
- [17. How do you handle uncaught exceptions in Node.js?](nodejs/017-how-do-you-handle-uncaught-exceptions-in-node-js.md)
- [18. Explain the role of the package.json file](nodejs/018-explain-the-role-of-the-package-json-file.md)
- [19. What is the role of Node Package Manager (npm)?](nodejs/019-what-is-the-role-of-node-package-manager-npm.md)
- [20. Difference between npm and Yarn](nodejs/020-difference-between-npm-and-yarn.md)
- [21. How do CommonJS and ES Modules differ in Node.js?](nodejs/021-how-do-commonjs-and-es-modules-differ-in-node-js.md)
- [22. Explain require(), module.exports, and exports](nodejs/022-explain-require-module-exports-and-exports.md)
- [23. What is the difference between require() and import?](nodejs/023-what-is-the-difference-between-require-and-import.md)
- [24. How do you implement circular dependencies?](nodejs/024-how-do-you-implement-circular-dependencies.md)
- [25. How do you import only specific functions from a module?](nodejs/025-how-do-you-import-only-specific-functions-from-a-module.md)
- [26. How does Node.js resolve module paths?](nodejs/026-how-does-node-js-resolve-module-paths.md)
- [27. Difference between local and global modules](nodejs/027-difference-between-local-and-global-modules.md)
- [28. How do you cache modules in Node.js?](nodejs/028-how-do-you-cache-modules-in-node-js.md)
- [29. How do you clear the module cache?](nodejs/029-how-do-you-clear-the-module-cache.md)
- [30. What is the difference between core modules and user-defined modules?](nodejs/030-what-is-the-difference-between-core-modules-and-user-defined-modules.md)
- [31. Explain __dirname and __filename in Node.js](nodejs/031-explain-dirname-and-filename-in-node-js.md)
- [32. How does Node.js handle module scope?](nodejs/032-how-does-node-js-handle-module-scope.md)
- [33. How do you create a Node.js package?](nodejs/033-how-do-you-create-a-node-js-package.md)
- [34. How do you publish a Node.js package to npm?](nodejs/034-how-do-you-publish-a-node-js-package-to-npm.md)
- [35. What is the purpose of package-lock.json?](nodejs/035-what-is-the-purpose-of-package-lock-json.md)

#### Asynchronous Programming & Events (Q36–55)

- [36. What is a callback in Node.js?](nodejs/036-what-is-a-callback-in-node-js.md)
- [37. Explain callback hell and how to avoid it](nodejs/037-explain-callback-hell-and-how-to-avoid-it.md)
- [38. What are Promises and how are they used in Node.js?](nodejs/038-what-are-promises-and-how-are-they-used-in-node-js.md)
- [39. How does async/await work in Node.js?](nodejs/039-how-does-async-await-work-in-node-js.md)
- [40. What is the output of console.log(1); setTimeout(() => console.log(2), 0); Promise.resolve().then(() => console.log(3)); console.log(4);](nodejs/040-event-loop-output-example.md)
- [41. Difference between microtasks and macrotasks in Node.js](nodejs/041-difference-between-microtasks-and-macrotasks-in-node-js.md)
- [42. How do you handle errors in async functions?](nodejs/042-how-do-you-handle-errors-in-async-functions.md)
- [43. How do you perform multiple async operations in parallel?](nodejs/043-how-do-you-perform-multiple-async-operations-in-parallel.md)
- [44. How do you perform sequential async operations?](nodejs/044-how-do-you-perform-sequential-async-operations.md)
- [45. Difference between process.nextTick() and setImmediate()](nodejs/045-difference-between-process-nexttick-and-setimmediate.md)
- [46. How do streams handle backpressure?](nodejs/046-how-do-streams-handle-backpressure.md)
- [47. How do you implement event-driven architecture in Node.js?](nodejs/047-how-do-you-implement-event-driven-architecture-in-node-js.md)
- [48. Explain EventEmitter and its use cases](nodejs/048-explain-eventemitter-and-its-use-cases.md)
- [49. How do you remove a listener from an EventEmitter?](nodejs/049-how-do-you-remove-a-listener-from-an-eventemitter.md)
- [50. How do you promisify a callback-based function?](nodejs/050-how-do-you-promisify-a-callback-based-function.md)
- [51. What is the difference between fs.readFileSync and fs.readFile?](nodejs/051-what-is-the-difference-between-fs-readfilesync-and-fs-readfile.md)
- [52. What is the difference between synchronous and asynchronous fs operations?](nodejs/052-what-is-the-difference-between-synchronous-and-asynchronous-fs-operations.md)
- [53. How do you handle unhandled promise rejections?](nodejs/053-how-do-you-handle-unhandled-promise-rejections.md)
- [54. How do you implement graceful shutdown with async tasks?](nodejs/054-how-do-you-implement-graceful-shutdown-with-async-tasks.md)
- [55. How does Node.js handle long-running CPU-bound operations?](nodejs/055-how-does-node-js-handle-long-running-cpu-bound-operations.md)

#### File System & Buffers (Q56–70)

- [56. How do you read and write files in Node.js?](nodejs/056-how-do-you-read-and-write-files-in-node-js.md)
- [57. Difference between fs.readFile and fs.createReadStream](nodejs/057-difference-between-fs-readfile-and-fs-createreadstream.md)
- [58. How do you watch a file or directory for changes?](nodejs/058-how-do-you-watch-a-file-or-directory-for-changes.md)
- [59. How do you create directories programmatically?](nodejs/059-how-do-you-create-directories-programmatically.md)
- [60. How do you handle large files efficiently?](nodejs/060-how-do-you-handle-large-files-efficiently.md)
- [61. Difference between streams and buffers](nodejs/061-difference-between-streams-and-buffers.md)
- [62. How do you pipe streams together?](nodejs/062-how-do-you-pipe-streams-together.md)
- [63. What is a readable stream, writable stream, duplex stream?](nodejs/063-what-is-a-readable-stream-writable-stream-duplex-stream.md)
- [64. How do you implement file upload in Node.js?](nodejs/064-how-do-you-implement-file-upload-in-node-js.md)
- [65. What is the difference between Buffer and String?](nodejs/065-what-is-the-difference-between-buffer-and-string.md)
- [66. How do you convert a Buffer to a String and vice versa?](nodejs/066-how-do-you-convert-a-buffer-to-a-string-and-vice-versa.md)
- [67. How do you handle file permissions in Node.js?](nodejs/067-how-do-you-handle-file-permissions-in-node-js.md)
- [68. How do you delete files asynchronously?](nodejs/068-how-do-you-delete-files-asynchronously.md)
- [69. How do you read a JSON file asynchronously?](nodejs/069-how-do-you-read-a-json-file-asynchronously.md)
- [70. How do you use fs.promises API?](nodejs/070-how-do-you-use-fs-promises-api.md)

#### HTTP & Networking (Q71–85)

- [71. How do you create a basic HTTP server in Node.js?](nodejs/071-how-do-you-create-a-basic-http-server-in-node-js.md)
- [72. Difference between HTTP and HTTPS servers](nodejs/072-difference-between-http-and-https-servers.md)
- [73. How do you handle multiple requests in Node.js?](nodejs/073-how-do-you-handle-multiple-requests-in-node-js.md)
- [74. How does Node.js handle keep-alive connections?](nodejs/074-how-does-node-js-handle-keep-alive-connections.md)
- [75. What are HTTP/2 features supported by Node.js?](nodejs/075-what-are-http-2-features-supported-by-node-js.md)
- [76. How do you send a file as a response to a client?](nodejs/076-how-do-you-send-a-file-as-a-response-to-a-client.md)
- [77. How do you implement routing without a framework?](nodejs/077-how-do-you-implement-routing-without-a-framework.md)
- [78. How do you parse request body manually in Node.js?](nodejs/078-how-do-you-parse-request-body-manually-in-node-js.md)
- [79. How do you handle query parameters and URL params?](nodejs/079-how-do-you-handle-query-parameters-and-url-params.md)
- [80. How do you implement CORS in Node.js?](nodejs/080-how-do-you-implement-cors-in-node-js.md)
- [81. How do you handle request timeouts?](nodejs/081-how-do-you-handle-request-timeouts.md)
- [82. How do you implement rate limiting?](nodejs/082-how-do-you-implement-rate-limiting.md)
- [83. What are the common status codes and their use?](nodejs/083-what-are-the-common-status-codes-and-their-use.md)
- [84. How do you handle cookies in Node.js?](nodejs/084-how-do-you-handle-cookies-in-node-js.md)
- [85. Difference between HTTP and WebSocket connections](nodejs/085-difference-between-http-and-websocket-connections.md)

#### Express.js (Q86–100)

- [86. How does Express.js integrate with Node.js?](nodejs/086-how-does-express-js-integrate-with-node-js.md)
- [87. How do you create middleware in Express?](nodejs/087-how-do-you-create-middleware-in-express.md)
- [88. Difference between application-level and router-level middleware](nodejs/088-difference-between-application-level-and-router-level-middleware.md)
- [89. How do you handle errors in Express?](nodejs/089-how-do-you-handle-errors-in-express.md)
- [90. How do you implement authentication in Express?](nodejs/090-how-do-you-implement-authentication-in-express.md)
- [91. How do you implement route parameters?](nodejs/091-how-do-you-implement-route-parameters.md)
- [92. How do you implement query parameters in Express?](nodejs/092-how-do-you-implement-query-parameters-in-express.md)
- [93. How do you use Express Router for modular routes?](nodejs/093-how-do-you-use-express-router-for-modular-routes.md)
- [94. Difference between next() and res.send()](nodejs/094-difference-between-next-and-res-send.md)
- [95. How do you serve static files in Express?](nodejs/095-how-do-you-serve-static-files-in-express.md)
- [96. How do you implement file upload in Express?](nodejs/096-how-do-you-implement-file-upload-in-express.md)
- [97. How do you implement request validation?](nodejs/097-how-do-you-implement-request-validation.md)
- [98. How do you implement logging middleware?](nodejs/098-how-do-you-implement-logging-middleware.md)
- [99. How do you implement security headers?](nodejs/099-how-do-you-implement-security-headers.md)
- [100. How do you handle 404 and 500 errors in Express?](nodejs/100-how-do-you-handle-404-and-500-errors-in-express.md)

#### Streams & Real-time APIs (Q101–115)

- [101. What are Node.js streams?](nodejs/101-what-are-node-js-streams.md)
- [102. Difference between Readable and Writable streams](nodejs/102-difference-between-readable-and-writable-streams.md)
- [103. How do you implement pipe and chain streams?](nodejs/103-how-do-you-implement-pipe-and-chain-streams.md)
- [104. What is a Transform stream?](nodejs/104-what-is-a-transform-stream.md)
- [105. How do you handle backpressure in streams?](nodejs/105-how-do-you-handle-backpressure-in-streams.md)
- [106. Difference between buffer and stream](nodejs/106-difference-between-buffer-and-stream.md)
- [107. How do you read a stream line by line?](nodejs/107-how-do-you-read-a-stream-line-by-line.md)
- [108. How do you compress and decompress streams using zlib?](nodejs/108-how-do-you-compress-and-decompress-streams-using-zlib.md)
- [109. How do you implement streaming file uploads?](nodejs/109-how-do-you-implement-streaming-file-uploads.md)
- [110. How do you stream data from a database to HTTP response?](nodejs/110-how-do-you-stream-data-from-a-database-to-http-response.md)
- [111. What are the advantages of using streams over buffers?](nodejs/111-what-are-the-advantages-of-using-streams-over-buffers.md)
- [112. How do you implement real-time streaming APIs?](nodejs/112-how-do-you-implement-real-time-streaming-apis.md)
- [113. How do you handle errors in streams?](nodejs/113-how-do-you-handle-errors-in-streams.md)
- [114. How do you pause and resume a stream?](nodejs/114-how-do-you-pause-and-resume-a-stream.md)
- [115. How do you convert a stream to a Promise?](nodejs/115-how-do-you-convert-a-stream-to-a-promise.md)

#### Security (Q116–125)

- [116. How do you prevent SQL injection in Node.js apps?](nodejs/116-how-do-you-prevent-sql-injection-in-node-js-apps.md)
- [117. How do you prevent XSS attacks in Node.js?](nodejs/117-how-do-you-prevent-xss-attacks-in-node-js.md)
- [118. How do you secure Express apps using helmet?](nodejs/118-how-do-you-secure-express-apps-using-helmet.md)
- [119. How do you hash passwords in Node.js?](nodejs/119-how-do-you-hash-passwords-in-node-js.md)
- [120. Difference between JWT and session-based authentication](nodejs/120-difference-between-jwt-and-session-based-authentication.md)
- [121. How do you implement HTTPS in Node.js?](nodejs/121-how-do-you-implement-https-in-node-js.md)
- [122. How do you manage secrets in Node.js applications?](nodejs/122-how-do-you-manage-secrets-in-node-js-applications.md)
- [123. How do you prevent brute-force attacks?](nodejs/123-how-do-you-prevent-brute-force-attacks.md)
- [124. How do you validate user input securely?](nodejs/124-how-do-you-validate-user-input-securely.md)
- [125. How do you sanitize data before database insertion?](nodejs/125-how-do-you-sanitize-data-before-database-insertion.md)

#### Performance & Scalability (Q126–140)

- [126. How do you scale Node.js applications horizontally?](nodejs/126-how-do-you-scale-node-js-applications-horizontally.md)
- [127. How do you handle clustering in Node.js?](nodejs/127-how-do-you-handle-clustering-in-node-js.md)
- [128. What is the cluster module?](nodejs/128-what-is-the-cluster-module.md)
- [129. How do you handle CPU-bound tasks in Node.js?](nodejs/129-how-do-you-handle-cpu-bound-tasks-in-node-js.md)
- [130. Difference between child_process and worker_threads](nodejs/130-difference-between-child-process-and-worker-threads.md)
- [131. How do you monitor memory usage?](nodejs/131-how-do-you-monitor-memory-usage.md)
- [132. How do you detect and prevent memory leaks?](nodejs/132-how-do-you-detect-and-prevent-memory-leaks.md)
- [133. How do you profile Node.js applications?](nodejs/133-how-do-you-profile-node-js-applications.md)
- [134. How do you optimize Node.js startup time?](nodejs/134-how-do-you-optimize-node-js-startup-time.md)
- [135. How do you implement caching in Node.js?](nodejs/135-how-do-you-implement-caching-in-node-js.md)
- [136. How do you handle slow clients and avoid blocking?](nodejs/136-how-do-you-handle-slow-clients-and-avoid-blocking.md)
- [137. How do you handle large concurrent requests?](nodejs/137-how-do-you-handle-large-concurrent-requests.md)
- [138. What is PM2 and how does it help?](nodejs/138-what-is-pm2-and-how-does-it-help.md)
- [139. How do you implement logging for performance monitoring?](nodejs/139-how-do-you-implement-logging-for-performance-monitoring.md)
- [140. How do you use Node.js with a reverse proxy like Nginx?](nodejs/140-how-do-you-use-node-js-with-a-reverse-proxy-like-nginx.md)

#### Debugging, Testing & CI (Q141–150)

- [141. How do you debug Node.js applications?](nodejs/141-how-do-you-debug-node-js-applications.md)
- [142. What is the Node.js debugger?](nodejs/142-what-is-the-node-js-debugger.md)
- [143. How do you use console.time() and console.timeEnd() for profiling?](nodejs/143-how-do-you-use-console-time-and-console-timeend-for-profiling.md)
- [144. How do you write unit tests for Node.js apps?](nodejs/144-how-do-you-write-unit-tests-for-node-js-apps.md)
- [145. What is Mocha/Chai/Jest and how do you use them with Node.js?](nodejs/145-what-is-mocha-chai-jest-and-how-do-you-use-them-with-node-js.md)
- [146. How do you mock modules in Node.js tests?](nodejs/146-how-do-you-mock-modules-in-node-js-tests.md)
- [147. How do you test asynchronous functions?](nodejs/147-how-do-you-test-asynchronous-functions.md)
- [148. How do you write integration tests for Express endpoints?](nodejs/148-how-do-you-write-integration-tests-for-express-endpoints.md)
- [149. How do you capture unhandled exceptions during tests?](nodejs/149-how-do-you-capture-unhandled-exceptions-during-tests.md)
- [150. How do you implement continuous integration for Node.js apps?](nodejs/150-how-do-you-implement-continuous-integration-for-node-js-apps.md)

*Examples are focused study snippets; some assume surrounding Express, database, or other setup. Use `await` inside an async function or an ES module.*
<!-- questions:end -->

## How notes are organized

Each question gets a Markdown file in its topic folder. For example, a question about the Node.js event loop belongs in `nodejs/event-loop.md`. The index groups links by topic.

## Saving from the dedicated interview chat

- Save only interview questions and answers from the chat designated for this repository. Skip setup messages, personal details, credentials and private project material.
- Check the index and related files before writing. Update the existing note for a repeated question or follow-up.
- Use the question as the heading. Write a clear 100–150 word answer and add a short TypeScript example when useful.
- Add a link under the matching topic in the index when creating a note. Replace the empty message on the first save.
- Verify the note and index on GitHub before reporting success. Return the note link in chat.

The chat assistant performs these steps when answering with GitHub access. This repository does not monitor chats.
