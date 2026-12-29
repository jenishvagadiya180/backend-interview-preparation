# 120. Difference between JWT and session-based authentication

JWT authentication commonly uses a signed access token that carries claims and can be verified without a session lookup. The client stores the token, and services verify its signature and claims. JWTs are signed, not necessarily encrypted, so avoid secrets in the payload. Session-based authentication stores authentication state on the server and gives the client an opaque session identifier, typically in a secure cookie. Sessions can be centrally revoked easily, while stateless JWT revocation requires extra mechanisms or short expiry. Redis can provide shared session storage across servers. Choose based on security, revocation, architecture and operational requirements.

## Example

Example: use a short-lived JWT with refresh-token rotation for APIs, or an HttpOnly cookie with a Redis-backed session for a web app.
