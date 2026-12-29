# 107. How do you read a stream line by line?

Node's built-in readline module provides an interface for consuming lines from a readable stream. Create an interface with a file read stream as input and set `crlfDelay: Infinity` to handle CRLF line endings. Use the line event for synchronous line processing, or async iteration when each line requires awaiting work. This avoids reading an entire text file into memory, although extremely long individual lines still require care. Handle file errors and close the interface when finished. It is useful for text logs and line-oriented formats; CSV with quoted multiline fields needs a proper streaming CSV parser.

## Example

```js
const fs = require('node:fs');
const readline = require('node:readline');
const rl = readline.createInterface({ input: fs.createReadStream('data.txt'), crlfDelay: Infinity });
for await (const line of rl) console.log(line);
```
