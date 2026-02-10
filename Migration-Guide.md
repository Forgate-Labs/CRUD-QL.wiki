# Migration Guide

This guide helps you migrate from older versions of CRUD-QL to the latest version with new features and improvements.

## Version 0.4.0 New Features

### Lifecycle Hooks

Version 0.4.0 introduces lifecycle hooks — callbacks that execute between deserialization and validation during Create and Update operations. Use them for multi-tenancy, audit fields, or any cross-cutting concern.

**Global hooks** (run for all entities):
```csharp
builder.Services.AddCrudQl()
    .OnEntityCreating((entity, httpContext) =>
    {
        // Populate TenantId from JWT claim
        if (entity is IEntity<int> e)
        {
            var claim = httpContext.User.FindFirst("tenant_id");
            if (claim != null && int.TryParse(claim.Value, out var tenantId))
                e.TenantId = tenantId;
        }
    })
    .OnEntityUpdating((entity, httpContext) =>
    {
        // Set audit fields
        if (entity is IEntity<int> e)
            e.EditedAt = DateTime.UtcNow;
    })
    .AddEntity<Product>(cfg => { /* ... */ })
    .AddEntitiesFromDbContext<AppDbContext>();
```

**Per-entity hooks** (strongly-typed, run only for a specific entity):
```csharp
.AddEntity<Product>(cfg =>
{
    cfg.OnCreating((product, httpContext) =>
    {
        product.Slug = product.Name.ToLowerInvariant().Replace(' ', '-');
    });
})
```

Hooks execute in order: Global hooks first, then per-entity hooks, all before validation.

See [Configuration - Lifecycle Hooks](Configuration-Builder-Services#11-lifecycle-hooks-v040) for complete documentation.

---

## Version 0.3.1 New Features

### Summary
Version 0.3.1 adds powerful query capabilities to GET operations:
- **Ordering (orderBy)**: Sort results by one or multiple fields
- **Pagination**: Offset-based pagination with configurable limits
- **Database Indexes**: Declarative index configuration with automatic EF Core integration

### 1. Ordering Support
Sort query results by one or more fields:

**Query examples**:
```
GET /crud?entity=Product&orderBy=price:asc
GET /crud?entity=Product&orderBy=price:asc,name:desc
```

**Configuration**:
```csharp
.AddEntity<Product>(cfg =>
{
    cfg.ConfigureOrdering(ordering =>
    {
        // Restrict to specific fields (optional)
        ordering.AllowOrderBy(p => p.Price, p => p.Name);

        // Set default ordering (optional)
        ordering.WithDefault(p => p.CreatedAt, OrderDirection.Descending);
    });
})
```

**Important notes**:
- By default, all fields can be ordered
- Use `AllowOrderBy` to restrict ordering to specific fields
- `WithDefault` sets the default ordering when `orderBy` is not specified
- Setting a default does NOT restrict which fields can be ordered

See [Read - Ordering](Read#ordering-orderby) for complete documentation.

### 2. Pagination Support
Paginate large result sets with offset-based pagination:

**Query examples**:
```
GET /crud?entity=Product&page=1&pageSize=20
GET /crud?entity=Product&page=2&pageSize=20&includeCount=true
```

**Response with pagination**:
```json
{
  "data": [...],
  "pagination": {
    "page": 1,
    "pageSize": 20,
    "hasNextPage": true,
    "hasPreviousPage": false,
    "totalRecords": 42,  // Only when includeCount=true
    "totalPages": 3      // Only when includeCount=true
  }
}
```

**Configuration**:
```csharp
.AddEntity<Product>(cfg =>
{
    cfg.ConfigurePagination(defaultPageSize: 50, maxPageSize: 100);
})
```

**Default values**:
- `defaultPageSize`: 50
- `maxPageSize`: 1000

See [Read - Pagination](Read#pagination) for complete documentation.

### 3. Database Index Configuration
Configure database indexes declaratively with automatic EF Core integration:

**Simple index**:
```csharp
cfg.ConfigureIndexes(indexes =>
{
    indexes.HasIndex(p => p.Price);
});
```

**Composite index**:
```csharp
indexes.HasIndex(idx =>
{
    idx.HasField(p => p.Category, IndexSortOrder.Ascending);
    idx.HasField(p => p.Price, IndexSortOrder.Descending);
}, indexName: "IX_Product_Category_Price");
```

**Unique index**:
```csharp
indexes.HasIndex(idx =>
{
    idx.HasField(p => p.Name);
    idx.IsUnique();
});
```

**Partial index** (with filter):
```csharp
indexes.HasIndex(idx =>
{
    idx.HasField(p => p.CreatedAt, IndexSortOrder.Descending);
    idx.HasFilter("[IsDeleted] = 0");
}, indexName: "IX_Product_Active");
```

**Automatic application**:
Indexes are automatically applied to your EF Core model via `IModelCustomizer`. No need to modify `OnModelCreating`!

After configuring indexes:
1. Generate migration: `dotnet ef migrations add AddProductIndexes`
2. Update database: `dotnet ef database update`

See [Configuration - Database Index Configuration](Configuration-Builder-Services#10-database-index-configuration-v031) for complete documentation.

### 4. Combining Features
All new features work together seamlessly:

```
GET /crud?entity=Product
    &orderBy=price:asc
    &page=1
    &pageSize=20
    &includeCount=true
    &select=id,name,price
    &filter=%7B%22field%22%3A%22price%22%2C%22op%22%3A%22gte%22%2C%22value%22%3A10%7D
```

This query:
- Filters products with price >= 10
- Orders by price ascending
- Returns page 1 with 20 items
- Includes total count
- Selects only id, name, and price fields

---

## Version 0.1.0 Breaking Changes

### 1. Mandatory CRUD Action Configuration
**Change**: All policies must now configure all four CRUD actions (Create, Read, Update, Delete).

**Before** (would throw error):
```csharp
public sealed class ProductPolicy : CrudPolicy<Product>
{
    public ProductPolicy()
    {
        Allow(CrudAction.Read).ForRoles("Admin");
        // Missing Create, Update, Delete - this now throws InvalidOperationException
    }
}
```

**After**:
```csharp
public sealed class ProductPolicy : CrudPolicy<Product>
{
    public ProductPolicy()
    {
        AllowRead("Admin");
        AllowCreate("Admin");
        AllowUpdate("Admin");
        AllowDelete("Admin");
    }
}
```

**Or use Block methods** for actions you want to deny:
```csharp
public sealed class ReadOnlyProductPolicy : CrudPolicy<Product>
{
    public ReadOnlyProductPolicy()
    {
        AllowRead("Admin", "Support");
        BlockCreate();  // Explicitly deny
        BlockUpdate();  // Explicitly deny
        BlockDelete();  // Explicitly deny
    }
}
```

### 2. New Verb-Specific Permission Methods

**Change**: The old `Allow(CrudAction)` and `AllowAnonymous(CrudAction)` methods are now obsolete. Use the new verb-specific methods instead.

#### Role-based permissions

**Before** (deprecated):
```csharp
Allow(CrudAction.Read).ForRoles("Admin", "Support");
Allow(CrudAction.Create).ForRoles("Admin");
Allow(CrudAction.Update).ForRoles("Admin");
Allow(CrudAction.Delete).ForRoles("Admin");
```

**After**:
```csharp
AllowRead("Admin", "Support");
AllowCreate("Admin");
AllowUpdate("Admin");
AllowDelete("Admin");
```

#### Anonymous access

**Before** (deprecated):
```csharp
AllowAnonymous(CrudAction.Read);
Allow(CrudAction.Create).ForRoles("Admin");
Allow(CrudAction.Update).ForRoles("Admin");
Allow(CrudAction.Delete).ForRoles("Admin");
```

**After**:
```csharp
AllowAnonymousRead();
AllowCreate("Admin");
AllowUpdate("Admin");
AllowDelete("Admin");
```

### 3. Mandatory Field Configuration for Read and Create

**Change**: Read and Create actions **MUST** now call either `.ForFields()` or `.ForAllFields()`. This is mandatory to ensure explicit field access configuration.

**Before** (implicit full access):
```csharp
Allow(CrudAction.Read).ForRoles("Admin");  // Implicitly allowed all fields
Allow(CrudAction.Create).ForRoles("Admin");  // Implicitly allowed all fields
```

**After** (explicit full access):
```csharp
AllowRead("Admin").ForAllFields();  // Explicitly allow all fields - REQUIRED
AllowCreate("Admin").ForAllFields();  // Explicitly allow all fields - REQUIRED
```

**With restricted fields**:
```csharp
AllowRead("Support").ForFields(p => p.Id, p => p.Name);  // Only specific fields
AllowRead("Admin").ForAllFields();  // All fields
AllowCreate("Support").ForFields(p => p.Name, p => p.Price);  // Only specific fields
AllowCreate("Admin").ForAllFields();  // All fields
```

**Anonymous access also requires field configuration**:
```csharp
AllowAnonymousRead().ForAllFields();  // REQUIRED
AllowAnonymousCreate().ForAllFields();  // REQUIRED
```

**Note**: Update and Delete do NOT require `.ForFields()` or `.ForAllFields()`.

### 4. New Block Methods

**New feature**: You can now explicitly block CRUD actions.

```csharp
public sealed class ReadOnlyPolicy : CrudPolicy<Product>
{
    public ReadOnlyPolicy()
    {
        AllowRead("Admin").ForAllFields();
        BlockCreate();  // Explicitly deny create
        BlockUpdate();  // Explicitly deny update
        BlockDelete();  // Explicitly deny delete
    }
}
```

## Complete Migration Example

### Before (v0.0.x):
```csharp
public sealed class ProductPolicy : CrudPolicy<Product>
{
    public ProductPolicy()
    {
        Allow(CrudAction.Read).ForRoles("Support").ForFields(p => p.Id, p => p.Name);
        Allow(CrudAction.Read).ForRoles("Admin");
        Allow(CrudAction.Create).ForRoles("Admin", "Support");
        Allow(CrudAction.Update).ForRoles("Admin");
        Allow(CrudAction.Delete).ForRoles("Admin");
    }
}
```

### After (v0.1.0):
```csharp
public sealed class ProductPolicy : CrudPolicy<Product>
{
    public ProductPolicy()
    {
        AllowRead("Support").ForFields(p => p.Id, p => p.Name);
        AllowRead("Admin").ForAllFields();
        AllowCreate("Admin", "Support").ForAllFields();
        AllowUpdate("Admin");
        AllowDelete("Admin");
    }
}
```

## New Features in v0.1.0

### Soft Delete
Configure soft delete behavior to mark records as deleted instead of removing them:

```csharp
public sealed class ProductPolicy : CrudPolicy<Product>
{
    public ProductPolicy()
    {
        AllowRead("Admin").ForAllFields();
        AllowCreate("Admin").ForAllFields();
        AllowUpdate("Admin");

        // Soft delete with flag and timestamp
        AllowDelete("Admin").DeleteWithColumn(p => p.Deleted, p => p.DeletedAt, useUtc: true);
    }
}
```

See [Delete - Soft Delete](Delete#soft-delete) for more details.

### Custom Suppression Values
Customize the mask value for restricted fields:

```csharp
public sealed class ProductPolicy : CrudPolicy<Product>
{
    public ProductPolicy()
    {
        UseSupression("***HIDDEN***");  // Default is "****"

        AllowRead("Support").ForFields(p => p.Id, p => p.Name);
        AllowRead("Admin").ForAllFields();
        AllowCreate("Admin").ForAllFields();
        AllowUpdate("Admin");
        AllowDelete("Admin");
        // Other fields will show "***HIDDEN***" for Support role
    }
}
```

## API Reference

### New methods:
- `AllowRead(params string[] roles)`
- `AllowCreate(params string[] roles)`
- `AllowUpdate(params string[] roles)`
- `AllowDelete(params string[] roles)`
- `AllowAnonymousRead()`
- `AllowAnonymousCreate()`
- `AllowAnonymousUpdate()`
- `AllowAnonymousDelete()`
- `BlockRead()`
- `BlockCreate()`
- `BlockUpdate()`
- `BlockDelete()`
- `.ForAllFields()` (chainable)
- `.DeleteWithColumn(...)` (chainable)

### Deprecated methods:
- `Allow(CrudAction)` - Use `AllowRead`, `AllowCreate`, `AllowUpdate`, or `AllowDelete`
- `AllowAnonymous(CrudAction)` - Use `AllowAnonymousRead`, `AllowAnonymousCreate`, etc.
- `.ForRoles(params string[] roles)` - Pass roles directly to `Allow*` methods

The deprecated methods still work but will generate compiler warnings. They will be removed in a future version.
