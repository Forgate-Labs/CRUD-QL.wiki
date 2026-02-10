# Configuration in Builder.Services

This guide explains how to enable CRUD-QL in your ASP.NET Core project with EF Core.

## 1) NuGet package
- Install the `CrudQL.Service` package in your Web/API project.

## 2) Register services
In `Program.cs` (or `Startup`), configure authentication/authorization, EF Core, and CRUD-QL:

```csharp
var builder = WebApplication.CreateBuilder(args);

// (Optional) Authentication and authorization
builder.Services.AddAuthentication("Bearer").AddJwtBearer();
builder.Services.AddAuthorization();

// EF Core
builder.Services.AddDbContext<AppDbContext>(options =>
{
    // options.UseSqlServer(...); // or any other provider
});

// CRUD-QL
builder.Services.AddCrudQl()
    .AddEntity<Product>(cfg =>
    {
        // Authorization and projection policies (RBAC/ABAC)
        cfg.UsePolicy(new ProductPolicy());

        // Validators (FluentValidation)
        cfg.UseValidator(new ProductCreateValidator());
        cfg.UseValidator(new ProductUpdateValidator(), CrudAction.Update);
        cfg.UseValidator(new ProductDeleteValidator(), CrudAction.Delete);

        // Filter validator for reads (optional)
        // cfg.UseFilterValidator(new ProductReadFilterValidator());

        // Allowed includes for nested SELECT
        cfg.AllowInclude("category");                 // open to everyone
        cfg.AllowInclude("category.products");        // deeper chain
        cfg.AllowInclude("category", "catalog-admin"); // role-restricted

        // Pagination (optional) — NEW in v0.3.1
        cfg.ConfigurePagination(defaultPageSize: 50, maxPageSize: 100);

        // Ordering (optional) — NEW in v0.3.1
        cfg.ConfigureOrdering(ordering =>
        {
            ordering.AllowOrderBy(p => p.Price, p => p.Name);
            ordering.WithDefault(p => p.CreatedAt, OrderDirection.Descending);
        });

        // Database indexes (optional) — NEW in v0.3.1
        cfg.ConfigureIndexes(indexes =>
        {
            // Simple index
            indexes.HasIndex(p => p.Price);

            // Composite index with descending order
            indexes.HasIndex(idx =>
            {
                idx.HasField(p => p.Category, IndexSortOrder.Ascending);
                idx.HasField(p => p.Price, IndexSortOrder.Descending);
            }, indexName: "IX_Product_Category_Price");

            // Unique index
            indexes.HasIndex(idx =>
            {
                idx.HasField(p => p.Name);
                idx.IsUnique();
            });
        });
    })
    // Automatically discover entities from DbContext
    .AddEntitiesFromDbContext<AppDbContext>();

var app = builder.Build();

app.UseAuthentication();
app.UseAuthorization();

// Map the single /crud route
app.MapCrudQl();

app.Run();
```

## 3) How entity registration works
- `AddEntity<TEntity>()`: explicitly registers an entity and lets you configure policy, validators, and includes.
- `AddEntitiesFromDbContext<TContext>()`: scans the `DbContext` and automatically binds `DbSet<TEntity>` to registered entities (auto-discovery).

## 4) Authorization and field projection policies
Create a policy by inheriting from `CrudPolicy<TEntity>` to define:
- Who can execute each action (`Create`, `Read`, `Update`, `Delete`).
- Which fields each role can see for `Read` and `Create` (others will be masked with a suppression value like `****`).

**Important requirements**:
- All policies must configure all four CRUD actions (Create, Read, Update, Delete). Use `Block*` methods to explicitly deny actions you don't want to support.
- **`Read` and `Create` actions MUST call `.ForFields()` or `.ForAllFields()`** to explicitly configure field access. This ensures you consciously decide which fields are accessible/creatable.

Simple role-based example:

```csharp
public sealed class ProductPolicy : CrudPolicy<Product>
{
    public ProductPolicy()
    {
        // Only Admin or Support can read; Support sees Id and Name only
        AllowRead("Support").ForFields(p => p.Id, p => p.Name);
        AllowRead("Admin").ForAllFields();

        // Create allowed for Admin and Support with full field access
        AllowCreate("Admin", "Support").ForAllFields();

        // Update/Delete only for Admin
        AllowUpdate("Admin");
        AllowDelete("Admin");
    }
}
```

### Advanced examples

**Anonymous access**:
```csharp
public sealed class PublicProductPolicy : CrudPolicy<Product>
{
    public PublicProductPolicy()
    {
        AllowAnonymousRead().ForAllFields();  // Anyone can read all fields
        AllowCreate("Admin").ForAllFields();  // Only Admin can create
        AllowUpdate("Admin");
        AllowDelete("Admin");
    }
}
```

**Soft delete**:
```csharp
public sealed class SoftDeleteProductPolicy : CrudPolicy<Product>
{
    public SoftDeleteProductPolicy()
    {
        AllowRead("Admin").ForAllFields();
        AllowCreate("Admin").ForAllFields();
        AllowUpdate("Admin");

        // Soft delete: mark 'Deleted' flag and set 'DeletedAt' timestamp (UTC)
        AllowDelete("Admin").DeleteWithColumn(p => p.Deleted, p => p.DeletedAt, useUtc: true);
    }
}
```

**Blocking actions**:
```csharp
public sealed class ReadOnlyProductPolicy : CrudPolicy<Product>
{
    public ReadOnlyProductPolicy()
    {
        AllowRead("Support", "Admin").ForAllFields();
        BlockCreate();  // Explicitly deny create
        BlockUpdate();  // Explicitly deny update
        BlockDelete();  // Explicitly deny delete
    }
}
```

## 5) Validations (FluentValidation)
- `UseValidator(IValidator<TEntity>, params CrudAction[])`: validates the entity payload in the indicated pipeline(s).
- `UseFilterValidator(IValidator<CrudFilterContext>)`: validates the filter for read operations.

Create validator example:

```csharp
public class ProductCreateValidator : AbstractValidator<Product>
{
    public ProductCreateValidator()
    {
        RuleFor(x => x.Name).NotEmpty().MaximumLength(120);
        RuleFor(x => x.Price).GreaterThanOrEqualTo(0);
    }
}
```

## 6) Includes (joins) in Read
- Register includes with `AllowInclude("path", optionalRoles...)` during boot.
- Use nested `select` in requests to fetch relationships.
- Helpful error responses:
  - `422 Unprocessable Entity` for disallowed includes.
  - `400 Bad Request` for invalid paths.

## 7) Policy API Reference

### Action configuration methods
- `AllowRead(params string[] roles)` - Allow read access for specific roles
- `AllowCreate(params string[] roles)` - Allow create access for specific roles
- `AllowUpdate(params string[] roles)` - Allow update access for specific roles
- `AllowDelete(params string[] roles)` - Allow delete access for specific roles

### Anonymous access methods
- `AllowAnonymousRead()` - Allow anonymous read access
- `AllowAnonymousCreate()` - Allow anonymous create access
- `AllowAnonymousUpdate()` - Allow anonymous update access
- `AllowAnonymousDelete()` - Allow anonymous delete access

### Blocking methods
- `BlockRead()` - Explicitly deny read access
- `BlockCreate()` - Explicitly deny create access
- `BlockUpdate()` - Explicitly deny update access
- `BlockDelete()` - Explicitly deny delete access

### Field projection methods (chainable after AllowRead/AllowCreate/AllowAnonymousRead/AllowAnonymousCreate)
- `.ForFields(params Expression<Func<TEntity, object>>[] fields)` - Restrict response fields to specified properties
- `.ForAllFields()` - Allow access to all entity fields (no restriction)

**REQUIRED**: You must call either `.ForFields()` or `.ForAllFields()` after `AllowRead`, `AllowCreate`, `AllowAnonymousRead`, and `AllowAnonymousCreate`.

### Soft delete configuration (chainable after AllowDelete)
- `.DeleteWithColumn(Expression<Func<TEntity, bool>> flagSelector)` - Configure soft delete with flag only
- `.DeleteWithColumn(Expression<Func<TEntity, bool>> flagSelector, Expression<Func<TEntity, DateTime?>> timestampSelector, bool useUtc = true)` - Configure soft delete with flag and timestamp

### Suppression value
- `UseSupression(string value)` - Set custom mask value for restricted fields (default: `"****"`)

### Important notes
- All policies **must** configure all four CRUD actions (Create, Read, Update, Delete)
- Use `Block*` methods to explicitly deny actions you don't want to support
- **Read and Create actions REQUIRE `.ForFields()` or `.ForAllFields()`** - This is mandatory to ensure explicit field access configuration
- Field projections only apply to Read and Create operations
- Update and Delete do NOT require field configuration
- Soft delete automatically excludes deleted records from read queries

## 8) Pagination Configuration (v0.3.1)
Configure pagination limits for read operations:

```csharp
.AddEntity<Product>(cfg =>
{
    cfg.ConfigurePagination(defaultPageSize: 50, maxPageSize: 100);
})
```

**Parameters**:
- `defaultPageSize` (default: 50): Used when `pageSize` is not specified
- `maxPageSize` (default: 1000): Maximum allowed page size

**Usage in requests**:
```
GET /crud?entity=Product&page=1&pageSize=20&includeCount=true
```

See [Read - Pagination](Read#pagination) for more details.

## 9) Ordering Configuration (v0.3.1)
Control which fields can be ordered and set default ordering:

```csharp
.AddEntity<Product>(cfg =>
{
    cfg.ConfigureOrdering(ordering =>
    {
        // Restrict ordering to specific fields
        ordering.AllowOrderBy(p => p.Price);
        ordering.AllowOrderBy(p => p.Name);

        // Or allow multiple fields at once
        ordering.AllowOrderBy(p => p.Price, p => p.Name, p => p.CreatedAt);

        // Set default ordering (when orderBy is not specified)
        ordering.WithDefault(p => p.CreatedAt, OrderDirection.Descending);
    });
})
```

**Important notes**:
- If no fields are configured with `AllowOrderBy`, all fields can be ordered (default behavior)
- Setting a default with `WithDefault` does NOT restrict which fields can be ordered
- Default ordering is applied only when the request doesn't specify `orderBy`

**Usage in requests**:
```
GET /crud?entity=Product&orderBy=price:asc,name:desc
```

See [Read - Ordering](Read#ordering-orderby) for more details.

## 10) Database Index Configuration (v0.3.1)
Configure database indexes declaratively. Indexes are automatically applied to Entity Framework Core via `IModelCustomizer`.

### Simple index
```csharp
.AddEntity<Product>(cfg =>
{
    cfg.ConfigureIndexes(indexes =>
    {
        // Single field index
        indexes.HasIndex(p => p.Price);

        // With custom name and sort order
        indexes.HasIndex(
            p => p.CreatedAt,
            indexName: "IX_Product_CreatedAt_Desc",
            sortOrder: IndexSortOrder.Descending
        );
    });
})
```

### Composite index
```csharp
indexes.HasIndex(idx =>
{
    idx.HasField(p => p.Category, IndexSortOrder.Ascending);
    idx.HasField(p => p.Price, IndexSortOrder.Descending);
}, indexName: "IX_Product_Category_Price");
```

### Unique index
```csharp
indexes.HasIndex(idx =>
{
    idx.HasField(p => p.Name);
    idx.IsUnique();
}, indexName: "IX_Product_Name_Unique");
```

### Partial index (with filter)
```csharp
indexes.HasIndex(idx =>
{
    idx.HasField(p => p.CreatedAt, IndexSortOrder.Descending);
    idx.HasFilter("[IsDeleted] = 0");
}, indexName: "IX_Product_CreatedAt_Active");
```

### Automatic application
**✨ Indexes are applied automatically!** No need to configure `OnModelCreating` in your `DbContext`.

When you call `AddCrudQl()`, a custom `IModelCustomizer` is registered that applies all configured indexes to the EF Core model. After adding or changing index configuration:

1. Generate a migration: `dotnet ef migrations add AddProductIndexes`
2. Apply to database: `dotnet ef database update`

**Benefits**:
- Type-safe index configuration using expressions
- Centralized documentation alongside entity configuration
- Automatic application to EF Core model
- Optimizes queries for ordering and filtering

## 11) Lifecycle Hooks (v0.4.0)

Lifecycle hooks let you execute custom logic between deserialization and validation during Create and Update operations. This is ideal for populating audit fields, enforcing multi-tenancy, or any cross-cutting concern.

### Global hooks

Global hooks run for **every** entity on Create or Update:

```csharp
builder.Services.AddCrudQl()
    .OnEntityCreating((entity, httpContext) =>
    {
        if (entity is IEntity<int> e)
        {
            var tenantClaim = httpContext.User.FindFirst("tenant_id");
            if (tenantClaim != null && int.TryParse(tenantClaim.Value, out var tenantId))
                e.TenantId = tenantId;
            e.CreatedAt = DateTime.UtcNow;
        }
    })
    .OnEntityUpdating((entity, httpContext) =>
    {
        if (entity is IEntity<int> e)
        {
            e.EditedAt = DateTime.UtcNow;
            var userIdClaim = httpContext.User.FindFirst("user_id");
            if (userIdClaim != null && int.TryParse(userIdClaim.Value, out var userId))
                e.EditedById = userId;
        }
    })
    .AddEntity<Product>(cfg => { /* ... */ })
    .AddEntitiesFromDbContext<AppDbContext>();
```

### Per-entity hooks (typed)

Per-entity hooks run only for a specific entity type and provide strongly-typed access:

```csharp
.AddEntity<Product>(cfg =>
{
    cfg.UsePolicy(new ProductPolicy());
    cfg.UseValidator(new ProductCreateValidator());

    cfg.OnCreating((product, httpContext) =>
    {
        product.Slug = product.Name.ToLowerInvariant().Replace(' ', '-');
    });

    cfg.OnUpdating((product, httpContext) =>
    {
        product.Slug = product.Name.ToLowerInvariant().Replace(' ', '-');
    });
})
```

### Execution order

Hooks execute in this order during Create/Update:

1. Deserialize input (Create) or apply update fields (Update)
2. **Global hooks** (in registration order)
3. **Per-entity hooks** (in registration order)
4. Validate (FluentValidation)
5. Save to database

Since hooks run **before** validation, they can populate required fields (like `TenantId`) that would otherwise fail validation.

### API Reference

**Global (on `ICrudQlBuilder`)**:
- `OnEntityCreating(EntityLifecycleHook hook)` — runs before validation on Create
- `OnEntityUpdating(EntityLifecycleHook hook)` — runs before validation on Update

**Per-entity (on `CrudEntityBuilder<TEntity>`)**:
- `OnCreating(Action<TEntity, HttpContext> hook)` — typed hook for Create
- `OnUpdating(Action<TEntity, HttpContext> hook)` — typed hook for Update

The `EntityLifecycleHook` delegate signature is: `void EntityLifecycleHook(object entity, HttpContext httpContext)`

With this, your `/crud` endpoint is ready to handle `POST`, `GET`, `PUT`, and `DELETE` using the JSON-QL shape.
