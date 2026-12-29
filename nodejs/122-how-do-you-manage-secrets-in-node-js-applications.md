# 122. How do you manage secrets in Node.js applications?

Secrets include database credentials, API keys, signing keys and payment-service credentials. Keep them outside source code and Git history. Read required configuration through environment variables or a dedicated secret manager and validate it at startup. For local development, a gitignored .env file is convenient; commit only a placeholder .env.example. In production, use appropriate secret management solutions such as AWS Secrets Manager, Vault or your orchestration platform's secret facilities. Restrict access using least privilege, rotate credentials and prevent secrets from appearing in logs or client responses. If a credential leaks, revoke and replace it promptly.

## Example

```ts
const jwtSecret = process.env.JWT_SECRET;
if (!jwtSecret) throw new Error('JWT_SECRET is required');
```
