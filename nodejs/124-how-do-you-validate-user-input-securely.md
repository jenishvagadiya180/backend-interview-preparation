# 124. How do you validate user input securely?

Always validate untrusted input on the server, even when the frontend validates it. Define allowlisted schemas for request bodies, parameters and query values using libraries like Zod or Joi. Check types, lengths, ranges, formats, required fields and business rules; reject unexpected fields where appropriate. Limit request body size and nested structures to reduce resource abuse. Use validated and normalized values in business logic. Authorization must separately verify that the user can act on the resource. Use parameterized queries for SQL and appropriate output encoding for rendered content. Validation is an important layer but cannot prevent every security vulnerability alone.

## Example

```ts
import { z } from 'zod';
const schema = z.object({ email: z.string().email(), age: z.number().int().min(18) }).strict();
const result = schema.safeParse(req.body);
```
