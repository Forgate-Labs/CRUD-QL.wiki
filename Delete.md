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

## Soft Delete
Instead of permanently removing records from the database, you can configure soft delete behavior using the `DeleteWithColumn` method in your policy. This marks records as deleted without actually removing them.

### Configuration
Configure soft delete in your entity policy:

```csharp
public sealed class ProductPolicy : CrudPolicy<Product>
{
    public ProductPolicy()
    {
        AllowRead("Admin");
        AllowCreate("Admin");
        AllowUpdate("Admin");

        // Soft delete with flag only
        AllowDelete("Admin").DeleteWithColumn(p => p.Deleted);

        // OR: Soft delete with flag and timestamp (UTC)
        AllowDelete("Admin").DeleteWithColumn(p => p.Deleted, p => p.DeletedAt, useUtc: true);

        // OR: Soft delete with flag and timestamp (local time)
        AllowDelete("Admin").DeleteWithColumn(p => p.Deleted, p => p.DeletedAt, useUtc: false);
    }
}
```

### Entity requirements
Your entity must have the appropriate properties:

```csharp
public sealed class Product
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public bool Deleted { get; set; }  // Required for soft delete
    public DateTime? DeletedAt { get; set; }  // Optional timestamp
}
```

### Behavior
- Soft-deleted records are automatically excluded from read queries
- Attempting to delete an already-deleted record returns `400 Bad Request` with message `"Entity is already deleted"`
- The timestamp (if configured) is set to the current time when deleting

## Common errors
- `400 Bad Request`
  - `Payload must be a JSON object` (when an invalid body is sent)
  - `Missing 'key' object` (when neither query `id` nor body `key.id` are provided)
  - `Entity is already deleted` (when attempting to soft-delete an already deleted record)
- `401 Unauthorized`
  - `User is not authorized to perform Delete on <Entity>`
