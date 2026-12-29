# 64. How do you implement file upload in Node.js?

A typical Express upload endpoint uses Multer to parse multipart/form-data. Configure disk storage or a suitable storage engine, generate safe unique filenames and apply file-size and count limits. The middleware exposes uploaded file metadata through `req.file` or `req.files`. Validate the actual content, authorize users and handle missing files or upload errors. Store private files outside public directories. Large files can be streamed to object storage, or uploaded directly using short-lived presigned URLs instead of passing through the server. Remove incomplete or rejected uploads and avoid storing entire large files in memory.

## Example

```js
const multer = require('multer');
const upload = multer({ dest: 'uploads/', limits: { fileSize: 5 * 1024 * 1024 } });
app.post('/upload', upload.single('file'), (req, res) => {
  if (!req.file) return res.sendStatus(400);
  res.sendStatus(201);
});
```
