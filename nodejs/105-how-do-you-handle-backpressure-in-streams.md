# 105. How do you handle backpressure in streams?

Backpressure occurs when a readable producer generates data faster than the writable consumer can handle it. In manual streaming, check the result of `writable.write(chunk)`. If it returns false, pause the readable stream and resume only when the writable emits drain. The highWaterMark sets a buffering threshold, not an absolute maximum allocation. Ignoring write's return value can cause large memory growth. Using pipe or pipeline automatically coordinates flow control across properly implemented streams. Also handle errors and client disconnections. Backpressure is especially important for slow clients, file downloads, database exports and large uploads.

## Example

```js
readable.on('data', chunk => {
  if (!writable.write(chunk)) readable.pause();
});
writable.on('drain', () => readable.resume());
readable.on('end', () => writable.end());
```
