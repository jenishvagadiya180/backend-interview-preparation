# 16. Explain process.env and how environment variables are used in Node.js

`process.env` is an object that exposes environment variables available to the running Node.js process. These variables configure ports, database URLs, application environment and credentials without hardcoding values. They are typically strings and may be undefined, so validate and convert them before use. In development, load a `.env` file using Node's environment-file support or dotenv. In production, inject configuration through the deployment environment and manage secrets securely. Commit an example environment file without real credentials, not the actual secret file. This allows one build to work across local, staging and production environments.

## Example

```ts
const port = Number(process.env.PORT ?? '3000');
if (!Number.isInteger(port) || port < 1 || port > 65535) {
  throw new Error('Invalid PORT');
}
```
