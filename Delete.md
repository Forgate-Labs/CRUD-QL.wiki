# Delete — DELETE /crud

Deletes an entity via the `/crud` route.

- Method: `DELETE /crud`
- Identify by query string `id` or by body `key.id`

## How to identify the entity
Two equivalent options:

1) Query string:
```
DELETE /crud?entity=Product&id=42
```

2) JSON body:
```json
{
  "entity": "Product",
  "key": { "id": 42 }
}
```

## Response
- Success: `204 No Content` (no body)
- Not found: `404 Not Found`
  - Body: `{ "message": "Entity '<id>' was not found" }`

## Common errors
- `400 Bad Request`
  - `Payload must be a JSON object` (when an invalid body is sent)
  - `Missing 'key' object` (when neither query `id` nor body `key.id` are provided)
- `401 Unauthorized`
  - `User is not authorized to perform Delete on <Entity>`
