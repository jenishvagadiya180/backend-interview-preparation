# 125. How do you sanitize data before database insertion?

Sanitization means cleaning or normalizing input into an acceptable form, such as trimming surrounding whitespace or normalizing a known email format. First validate expected types and limits, then normalize values according to business rules. Use allowlisted fields so clients cannot update sensitive properties like administrator roles. For rich HTML, sanitize with an appropriate library; for plain text, store valid data and apply correct output encoding when rendering it. Use parameterized database queries or safe ORM APIs, not manual sanitization as a SQL injection defense. Avoid changing meaningful user data or applying destructive normalization to passwords.

## Example

```ts
const schema = z.object({ name: z.string().trim().min(1), email: z.string().trim().email() }).strict();
const data = schema.parse(req.body);
await User.create({ name: data.name, email: data.email });
```
