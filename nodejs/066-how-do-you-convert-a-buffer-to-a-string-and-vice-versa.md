# 66. How do you convert a Buffer to a String and vice versa?

Use `Buffer.from(string, encoding)` to create a Buffer from text and `buffer.toString(encoding)` to decode a Buffer into a string. UTF-8 is the default encoding for these conversions. For arbitrary binary data such as an image, Base64 or hexadecimal provides a textual representation that can be decoded back into the original bytes. Do not decode arbitrary binary data as UTF-8 and expect a lossless round trip. When reading files without an encoding, Node's file-system API typically returns a Buffer. Choose the correct encoding based on the data format and the receiving system.

## Example

```js
const buffer = Buffer.from('Hello', 'utf8');
console.log(buffer.toString('utf8'));
const encoded = buffer.toString('base64');
console.log(Buffer.from(encoded, 'base64').toString());
```
