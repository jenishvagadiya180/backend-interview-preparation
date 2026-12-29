# 76. How do you send a file as a response to a client?

Use a readable stream to send a file incrementally instead of loading it into memory. Set the correct Content-Type and optionally Content-Disposition to indicate a download. With Express, `res.sendFile()` sends an absolute file path and `res.download()` sends a file as an attachment. With native Node, connect a readable file stream to the response. Handle missing files, permission failures and mid-stream errors, and clean up when the client disconnects. Never accept arbitrary paths without authorization and path restrictions. For large downloads, prefer streaming or an authorized object-storage URL.

## Example

```js
const path = require('node:path');
app.get('/download', (req, res, next) => {
  res.download(path.join(__dirname, 'files', 'document.pdf'), err => {
    if (err) next(err);
  });
});
```
