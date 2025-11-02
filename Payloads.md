# Payloads — Requests and Responses

This guide summarizes the input (request) and output (response) formats handled by the single `/crud` route.

For detailed examples and specific error cases, also see:
- [Create](Create)
- [Read](Read)
- [Update](Update)
- [Delete](Delete)

## General conventions
- The `entity` field identifies the type (e.g., `"Product"`).
- Field names use `camelCase` by convention, but the service also accepts the exact public property name.
- Errors return an object with `message` and, when applicable, an `errors` map with validation details.
- Role/attribute-based authorization can restrict operations and field projections (masked values).

## Create — POST /crud
Request:
```json
{
  "entity": "Product",
  "input": { "name": "Mouse Pro", "description": "Wireless", "price": 129.9, "currency": "USD" },
  "returning": ["id", "name", "description", "price", "currency"]
}
```
Response (201 Created):
```json
{
  "data": { "id": 42, "name": "Mouse Pro", "description": "Wireless", "price": 129.9, "currency": "USD" }
}
```
Notes:
- `returning` is optional; without it, all fields are returned (subject to projection/masking policies).

## Read — GET /crud
Request via query string:
```
GET /crud?entity=Product&select=id&select=name&select=price
```
Request via JSON body (with filter and includes):
```json
{
  "entity": "Product",
  "filter": { "and": [ { "field": "price", "op": "gte", "value": 10 } ] },
  "select": ["id", "name", { "category": ["id", "title"] }]
}
```
Response (200 OK):
```json
{
  "data": [ { "id": 1, "name": "Keyboard" }, { "id": 2, "name": "Mouse Pro" } ]
}
```
Notes:
- `select` is optional; without it, all fields are returned.
- Includes require prior configuration via `AllowInclude` and may depend on roles.

## Update — PUT /crud
Request:
```json
{
  "entity": "Product",
  "condition": { "field": "id", "op": "eq", "value": 42 },
  "update": { "description": "Low profile 60%", "price": 430.0 }
}
```
Response (200 OK):
```json
{ "affectedRows": 1 }
```
Notes:
- When no entities match: `404 Not Found` with `{ "message": "No entities matched the provided condition" }`.

## Delete — DELETE /crud
Request via query string:
```
DELETE /crud?entity=Product&id=42
```
Or via JSON body:
```json
{ "entity": "Product", "key": { "id": 42 } }
```
Response:
- Success: `204 No Content`
- Not found: `404 Not Found` with `{ "message": "Entity '<id>' was not found" }`

## Error handling and validation
- `400 Bad Request`
  - Invalid JSON, unknown fields, type conversion errors, validation (FluentValidation).
- `401 Unauthorized`
  - User not authorized per policies.
- `422 Unprocessable Entity`
  - Requested includes that are not allowed for the user/path.
