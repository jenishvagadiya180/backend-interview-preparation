# 119. How do you hash passwords in Node.js?

Password hashing transforms plaintext passwords into one-way, salted hashes for storage. Use a dedicated password-hashing algorithm such as Argon2id, bcrypt or scrypt rather than general-purpose fast hashes. A unique random salt means identical passwords produce different hashes. A configurable work factor increases the cost of guessing passwords. During login, compare the submitted password against the stored hash using the library's verification function. Choose a cost appropriate for your infrastructure and use asynchronous implementations to avoid blocking request handling. Never log or store plaintext passwords, and remember bcrypt's input length limitations when choosing a library.

## Example

```js
const bcrypt = require('bcrypt');
const hash = await bcrypt.hash(password, 12);
const valid = await bcrypt.compare(password, hash);
```
