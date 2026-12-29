# 65. What is the difference between Buffer and String?

A JavaScript string represents text using UTF-16 code units and is immutable. A Node Buffer represents bytes stored in memory and is mutable, with a fixed length. Buffers are designed for binary files, images, network packets and cryptographic data. Text can be encoded into bytes with `Buffer.from(text, 'utf8')`; bytes can be decoded with `buffer.toString('utf8')`. The number of string code units is not necessarily the number of bytes. For arbitrary binary data that must be represented as text, use Base64 or hexadecimal rather than assuming valid UTF-8. Base64 is not encryption.

## Example

```js
const text = 'Hello';
const buffer = Buffer.from(text, 'utf8');
console.log(buffer.length, buffer.toString('utf8'));
```
