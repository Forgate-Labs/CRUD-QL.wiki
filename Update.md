# Update — PUT /crud

Updates entities that match a condition through the `/crud` route.

- Method: `PUT /crud`
- Body: JSON

## Request payload
Example updating `Product` by `id`:

```json
{
  "entity": "Product",
  "condition": { "field": "id", "op": "eq", "value": 42 },
  "update": { "description": "Low profile 60%", "price": 430.0 }
}
```

Notes:
- `entity` is required.
- `condition` is required and must be an object; the service builds the predicate from it.
- `update` is required; only writable and known fields are applied.

## Response
Success status: `200 OK`.

```json
{ "affectedRows": 1 }
```

When no entities match the condition:

```
HTTP/1.1 404 Not Found
{ "message": "No entities matched the provided condition" }
```

## Common errors
- `400 Bad Request`
  - `Payload must be a JSON object`
  - `Missing 'condition' object for update operation`
  - `Missing 'update' object for update operation`
  - `Unable to convert value for '<field>'`
  - `Validation failed` (after applying the update, Update validators run)
- `401 Unauthorized`
  - `User is not authorized to perform Update on <Entity>`
