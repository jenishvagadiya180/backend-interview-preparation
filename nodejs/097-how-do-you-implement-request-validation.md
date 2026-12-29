# 97. How do you implement request validation?

Request validation checks that incoming body, path and query data matches expected types, formats, lengths and business rules. Use libraries such as Joi, Zod or express-validator, or reusable custom middleware. Define a schema for each endpoint and validate before executing business logic. Reject invalid input with a consistent 400 or suitable validation error response. Use the validated and transformed values rather than accessing unvalidated request fields again. Reject unexpected fields where appropriate and enforce limits on arrays and strings. Validation complements authentication, authorization and database constraints; it does not replace them.

## Example

```ts
import { z } from 'zod';
const schema = z.object({ name: z.string().min(1), email: z.string().email() });
app.post('/users', (req, res) => {
  const result = schema.safeParse(req.body);
  if (!result.success) return res.sendStatus(400);
  res.status(201).json(result.data);
});
```
