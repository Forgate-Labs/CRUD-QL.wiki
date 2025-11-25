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

**Important**: All policies must configure all four CRUD actions (Create, Read, Update, Delete). Use `Block*` methods to explicitly deny actions you don't want to support.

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
        AllowAnonymousRead();  // Anyone can read
        AllowCreate("Admin");  // Only Admin can create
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
        AllowRead("Admin");
        AllowCreate("Admin");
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

### Field projection methods (chainable after AllowRead/AllowCreate)
- `.ForFields(params Expression<Func<TEntity, object>>[] fields)` - Restrict response fields to specified properties
- `.ForAllFields()` - Allow access to all entity fields (no restriction)

### Soft delete configuration (chainable after AllowDelete)
- `.DeleteWithColumn(Expression<Func<TEntity, bool>> flagSelector)` - Configure soft delete with flag only
- `.DeleteWithColumn(Expression<Func<TEntity, bool>> flagSelector, Expression<Func<TEntity, DateTime?>> timestampSelector, bool useUtc = true)` - Configure soft delete with flag and timestamp

### Suppression value
- `UseSupression(string value)` - Set custom mask value for restricted fields (default: `"****"`)

### Important notes
- All policies **must** configure all four CRUD actions (Create, Read, Update, Delete)
- Use `Block*` methods to explicitly deny actions you don't want to support
- Field projections only apply to Read and Create operations
- Soft delete automatically excludes deleted records from read queries

With this, your `/crud` endpoint is ready to handle `POST`, `GET`, `PUT`, and `DELETE` using the JSON-QL shape.
