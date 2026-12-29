# 96. How do you implement file upload in Express?

Multer is a middleware commonly used to process multipart/form-data uploads in Express. Configure storage, limits and optional file filters. `upload.single('file')` processes one field, `upload.array()` accepts multiple files under one field, and `upload.fields()` handles named fields. The middleware exposes file metadata through req.file or req.files. Check that the expected files exist and validate their actual contents, not just client-supplied MIME types. Handle Multer errors and clean rejected or incomplete files. For large videos or scalable systems, consider direct uploads to object storage and asynchronous post-processing.

## Example

```js
const multer = require('multer');
const upload = multer({ dest: 'uploads/', limits: { fileSize: 5 * 1024 * 1024 } });
app.post('/upload', upload.single('file'), (req, res) => {
  if (!req.file) return res.sendStatus(400);
  res.status(201).json({ filename: req.file.filename });
});
```
