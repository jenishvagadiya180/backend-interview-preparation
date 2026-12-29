# 84. How do you handle cookies in Node.js?

Cookies are small values that browsers store and send with matching HTTP requests. The native HTTP API reads the Cookie header and sets Set-Cookie headers. Express can use cookie-parser for reading cookies and `res.cookie()` for setting them. Configure HttpOnly to restrict JavaScript access, Secure to require HTTPS, SameSite to help reduce cross-site request risks, and expiry or maxAge to control lifetime. Clear a cookie with matching path and domain options. For authentication, keep sensitive values protected, verify signatures or look up session IDs, and use CSRF protection where required.

## Example

```js
app.use(require('cookie-parser')());
res.cookie('sessionId', sessionId, {
  httpOnly: true, secure: true, sameSite: 'lax', maxAge: 3600000
});
const id = req.cookies.sessionId;
```
