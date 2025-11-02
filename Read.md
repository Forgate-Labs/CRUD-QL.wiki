# Read — GET /crud

Reads entities through the single `/crud` route.

- Method: `GET /crud`
- Query strings and/or JSON body (optional)

## Field selection (select)
You can provide fields in two ways:

1) Repeated query string:
```
GET /crud?entity=Product&select=id&select=name&select=price
```

2) JSON body (useful for filters and includes):
```json
{
  "entity": "Product",
  "select": ["id", "name", "price"]
}
```

When `select` is omitted, all public fields are returned (subject to projection policies if any).

## Filters (filter)
Filters are expressed in JSON and converted to LINQ expressions. Example:

```json
{
  "entity": "Product",
  "filter": {
    "and": [
      { "field": "price", "op": "gte", "value": 10 },
      { "field": "name", "op": "contains", "value": "Pro" }
    ]
  },
  "select": ["id", "name", "price"]
}
```

## Includes (joins) with nested select
To include relationships, use objects inside `select` and allow each path during bootstrapping with `AllowInclude(...)`:

```json
{
  "entity": "Product",
  "select": [
    "id",
    "name",
    { "category": ["id", "title"] }
  ]
}
```

Include-related errors:
- `422 Unprocessable Entity` when the requested path was not allowed via `AllowInclude` or the user lacks the required role.
- `400 Bad Request` when the path is not a navigation property or the field is unknown.

## Response
Expected status: `200 OK`.

```json
{
  "data": [
    { "id": 1, "name": "Keyboard", "price": 430.0 },
    { "id": 2, "name": "Mouse Pro", "price": 129.9 }
  ]
}
```

## Common errors
- `400 Bad Request`
  - `Payload must be a JSON object` (when an invalid body is sent)
  - `Select entries must be strings or objects`
  - `Select include '<path>' must be an array`
  - `Validation failed` (e.g., filter validation via FluentValidation)
- `401 Unauthorized`
  - `User is not authorized to perform Read on <Entity>`
- `422 Unprocessable Entity`
  - `Include '<path>' is not allowed for the current user`

## Tips
- Combine query-string `select` for simple reads with JSON-body filters when you need more expressiveness.
