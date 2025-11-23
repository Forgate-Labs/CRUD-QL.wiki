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

Simple role-based example:

```csharp
public sealed class ProductPolicy : CrudPolicy<Product>
{
    public ProductPolicy()
    {
        // Only Admin or Support can read; Support sees Id and Name only
        Allow(CrudAction.Read).ForRoles("Support").ForFields(p => p.Id, p => p.Name);
        Allow(CrudAction.Read).ForRoles("Admin");

        // Create allowed for Admin and Support (no field restriction)
        Allow(CrudAction.Create).ForRoles("Admin", "Support");

        // Update/Delete only for Admin
        Allow(CrudAction.Update).ForRoles("Admin");
        Allow(CrudAction.Delete).ForRoles("Admin");
		
		//Delete with soft delete
		Allow(CrudAction.Delete).ForRoles("admin").DeleteWithColumn(x=>x.Deleted, x=>x.DeletedAt);
		
		//Allow anonymous
		AllowAnonymous(CrudAction.Delete);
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

With this, your `/crud` endpoint is ready to handle `POST`, `GET`, `PUT`, and `DELETE` using the JSON-QL shape.
