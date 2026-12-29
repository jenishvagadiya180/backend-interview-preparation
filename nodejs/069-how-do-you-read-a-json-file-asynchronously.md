# 69. How do you read a JSON file asynchronously?

Read the file with `fs.readFile()` or the promise-based `node:fs/promises.readFile()`, specifying UTF-8 so the result is decoded as a string. Then call `JSON.parse()` to convert the text into a JavaScript value. Handle both file read errors and malformed JSON exceptions. If the file comes from an external source, validate the parsed structure before using its contents. This is convenient for small configuration and data files. For very large JSON files, use a streaming parser or a more suitable format such as NDJSON, because JSON.parse is synchronous and the entire file may consume substantial memory.

## Example

```js
const fs = require('node:fs/promises');
async function readJson(path) {
  const text = await fs.readFile(path, 'utf8');
  return JSON.parse(text);
}
readJson('data.json').then(console.log).catch(console.error);
```
