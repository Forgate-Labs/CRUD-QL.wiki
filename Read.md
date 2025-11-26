# Read — GET /crud

Reads entities through the single `/crud` route with support for field selection, filtering, ordering, and pagination.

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

## Ordering (orderBy)
**New in v0.3.1** — Sort results by one or more fields.

### Basic ordering
```
GET /crud?entity=Product&orderBy=price:asc
GET /crud?entity=Product&orderBy=name:desc
```

### Multiple fields
```
GET /crud?entity=Product&orderBy=price:asc,name:desc
```
This sorts by `price` ascending first, then by `name` descending for items with the same price.

### Directions
- `asc` or `ascending` (default)
- `desc` or `descending`

### Allowed fields configuration
By default, all fields can be ordered. To restrict ordering to specific fields, configure during entity registration:

```csharp
.AddEntity<Product>(cfg =>
{
    cfg.ConfigureOrdering(ordering =>
    {
        ordering.AllowOrderBy(p => p.Price);
        ordering.AllowOrderBy(p => p.Name);
    });
})
```

### Default ordering
Set a default ordering that applies when no `orderBy` is specified:

```csharp
cfg.ConfigureOrdering(ordering =>
{
    ordering.WithDefault(p => p.CreatedAt, OrderDirection.Descending);
});
```

### Ordering errors
- `400 Bad Request` with message `"Ordering by field '<field>' is not allowed"` when trying to order by a restricted field.
- `400 Bad Request` with message `"Invalid order direction '<value>'"` for invalid direction values.

## Pagination
**New in v0.3.1** — Paginate large result sets using offset-based pagination.

### Basic pagination
```
GET /crud?entity=Product&page=1&pageSize=10
```

### Pagination parameters
- `page` (required): Page number (starts at 1)
- `pageSize` (optional): Items per page (uses default if not specified)
- `includeCount` (optional): Set to `true` to include total record count

### Example with count
```
GET /crud?entity=Product&page=1&pageSize=10&includeCount=true
```

### Configuration
Configure default and maximum page sizes during entity registration:

```csharp
.AddEntity<Product>(cfg =>
{
    cfg.ConfigurePagination(defaultPageSize: 50, maxPageSize: 100);
})
```

Default values:
- `defaultPageSize`: 50
- `maxPageSize`: 1000

### Pagination response
When pagination is active, the response includes a `pagination` object:

```json
{
  "data": [...],
  "pagination": {
    "page": 1,
    "pageSize": 10,
    "hasNextPage": true,
    "hasPreviousPage": false,
    "totalRecords": 42,  // Only when includeCount=true
    "totalPages": 5      // Only when includeCount=true
  }
}
```

### Combining features
You can combine pagination with filtering, ordering, and field selection:

```
GET /crud?entity=Product&orderBy=price:asc&page=1&pageSize=20&select=id,name,price&filter=%7B%22field%22%3A%22price%22%2C%22op%22%3A%22gte%22%2C%22value%22%3A10%7D
```

### Pagination errors
- `400 Bad Request` with message `"Page must be greater than or equal to 1"`
- `400 Bad Request` with message `"PageSize must be greater than or equal to 1"`
- `400 Bad Request` with message `"PageSize cannot exceed <max>"` when exceeding configured maximum
- `400 Bad Request` with message `"When using pagination, 'page' parameter is required"` when only `pageSize` is provided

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
