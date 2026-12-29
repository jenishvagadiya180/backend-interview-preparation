# 91. How do you implement route parameters?

Route parameters are named dynamic segments of an Express path, defined using a colon followed by a parameter name. For example, `/users/:id` matches URLs such as `/users/101` and exposes the ID through `req.params.id`. You can use multiple parameters in one route, such as `userId` and `orderId`. These values are typically strings and must be validated before being used in database queries. Route parameters identify particular resources, while query parameters usually control optional searching or filtering. Apply authorization to the resource itself to avoid exposing another user's data.

## Example

```js
app.get('/users/:userId/orders/:orderId', (req, res) => {
  const { userId, orderId } = req.params;
  res.json({ userId, orderId });
});
```
