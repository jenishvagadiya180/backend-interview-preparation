# 78. How do you parse request body manually in Node.js?

The native HTTP request is a readable stream. For a JSON body, collect Buffer chunks or use asynchronous iteration, track the byte count and reject bodies that exceed the configured limit. After reading completes, concatenate the buffers, decode UTF-8 and call JSON.parse. Handle invalid JSON, stream failures, aborted requests and unsupported content types. Validate the resulting data against a schema before using it. Decoding after concatenating bytes correctly handles UTF-8 characters split between chunks. Express's `express.json()` middleware performs JSON parsing and supports a size limit, making it preferable for typical APIs.

## Example

```js
async function parseBody(req) {
  const chunks = [];
  let bytes = 0;
  for await (const chunk of req) {
    bytes += chunk.length;
    if (bytes > 1024 * 1024) throw new Error('Body too large');
    chunks.push(chunk);
  }
  return JSON.parse(Buffer.concat(chunks).toString('utf8'));
}
```
