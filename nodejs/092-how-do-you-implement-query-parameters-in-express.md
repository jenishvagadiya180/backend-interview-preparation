# 92. How do you implement query parameters in Express?

Express exposes query-string values through `req.query`. For example, `/users?page=2&limit=10` passes two optional parameters for pagination. Query parameters are useful for search, sorting, filtering and pagination. Treat them as untrusted input: validate their shape, convert expected strings into numbers or booleans, provide sensible defaults and limit maximum page sizes. Repeated parameters or parser configuration may result in values other than simple strings. Never directly pass a client-provided query object to the database. Build a controlled filter using explicitly permitted fields and values.

## Example

```js
app.get('/users', (req, res) => {
  const page = Number(req.query.page ?? 1);
  if (!Number.isInteger(page) || page < 1) return res.sendStatus(400);
  res.json({ page });
});
```
