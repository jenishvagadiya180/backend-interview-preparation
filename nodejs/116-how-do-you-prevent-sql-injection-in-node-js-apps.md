# 116. How do you prevent SQL injection in Node.js apps?

SQL injection occurs when untrusted data changes the structure of a database query. Use parameterized queries or prepared statements that keep SQL commands separate from input values. ORM methods in Sequelize or Prisma generally help when used correctly, but unsafe raw query concatenation can still introduce vulnerabilities. For dynamic table names, column names and sort expressions, select from a controlled allowlist because SQL parameters typically represent values, not identifiers. Validate input, grant the database user only necessary permissions and avoid exposing internal query errors. Never rely on manual string escaping alone.

## Example

```ts
const result = await pool.query('SELECT id, email FROM users WHERE email = $1', [email]);
```
