# 114. How do you pause and resume a stream?

A readable stream's `pause()` method stops the automatic emission of data events in flowing mode. Its `resume()` method switches it back to flowing mode, allowing buffered and newly arriving data to be consumed. `isPaused()` reports whether the readable stream is paused. Pausing does not close the stream or guarantee that all underlying I/O stops immediately. Use manual pause and resume when a consumer must wait for a writable drain event or complete asynchronous processing. For ordinary stream transfers, pipe or pipeline handles backpressure automatically and is usually simpler. Always handle errors and resource cleanup.

## Example

```js
readable.on('data', chunk => {
  if (!writable.write(chunk)) readable.pause();
});
writable.on('drain', () => readable.resume());
```
