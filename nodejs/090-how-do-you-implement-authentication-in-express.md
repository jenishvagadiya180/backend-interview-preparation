# 90. How do you implement authentication in Express?

Authentication verifies a user's identity. For JWT authentication, validate login credentials against a securely hashed password, then issue a short-lived signed access token. The client sends it in the Authorization Bearer header. Authentication middleware verifies the signature and expected claims such as expiry, issuer and audience, then attaches the verified identity to the request. Reject missing or invalid tokens with 401. Separate authorization middleware checks permissions for protected resources. Use HTTPS, secure secret or key management, rate limiting, appropriate refresh-token rotation and revocation strategies. Server-side sessions are another suitable option.

## Example

```js
function authenticate(req, res, next) {
  const token = req.headers.authorization?.match(/^Bearer (.+)$/i)?.[1];
  if (!token) return res.sendStatus(401);
  try {
    req.user = jwt.verify(token, process.env.JWT_SECRET, { algorithms: ['HS256'] });
    next();
  } catch { res.sendStatus(401); }
}
```
