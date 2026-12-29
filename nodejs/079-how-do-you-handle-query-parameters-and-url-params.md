# 79. How do you handle query parameters and URL params?

Query parameters appear after the question mark in a URL and commonly support searching, pagination, sorting and filtering. Route parameters appear in paths and identify particular resources, such as a user ID in `/users/101`. With native Node, use the URL class and its `searchParams` and `pathname` properties. Match path patterns and decode parameters appropriately. In Express, define route parameters using a colon and access them through `req.params`; use `req.query` for query data. Both come from the client and must be validated. Query values may have different shapes depending on the parser and repeated keys.

## Example

```js
app.get('/users/:id', (req, res) => {
  const { id } = req.params;
  const { include } = req.query;
  res.json({ id, include });
});
// GET /users/101?include=orders
```
