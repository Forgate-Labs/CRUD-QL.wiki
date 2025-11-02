# Create — POST /crud

Creates entities through the single `/crud` route.

- Method: `POST /crud`
- Body: JSON
- Content-Type: `application/json`

## Request payload
Example creating a `Product` and returning specific fields:

```json
{
  "entity": "Product",
  "input": {
    "name": "Mouse Pro",
    "description": "Wireless",
    "price": 129.9,
    "currency": "USD"
  },
  "returning": ["id", "name", "description", "price", "currency"]
}
```

Notes:
- `entity` is required.
- `input` is required and must contain only known fields.
- `returning` is optional; when omitted, all public fields are returned (subject to projection/masking policies, if configured).

## Response
Success status: `201 Created`.

```json
{
  "data": {
    "id": 42,
    "name": "Mouse Pro",
    "description": "Wireless",
    "price": 129.9,
    "currency": "USD"
  }
}
```

## Common errors
- `400 Bad Request`
  - `Payload must be a JSON object`
  - `Missing 'input' object for create operation`
  - `Unknown fields in payload` (unrecognized `fields` list)
  - `Validation failed` (FluentValidation integration)
- `401 Unauthorized`
  - `User is not authorized to perform Create on <Entity>` (when the authorization policy restricts Create)

## Notes
- Authorization and field projection rules can mask or restrict fields in `data`, according to your entity policy.
