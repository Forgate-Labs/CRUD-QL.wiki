# Real‑World Case — Product Catalog End‑to‑End

This guide walks through a realistic setup of CRUD‑QL for a small Product Catalog. It covers project configuration, entities, authorization, validation, includes (joins), and example requests/responses using the single `/crud` endpoint.

Goal: expose full CRUD for `Product` and safe includes for `Category` with role‑based authorization and validation.

## Prerequisites
- .NET 8 (or 7)
- Packages:
  - `CrudQL.Service`
  - `FluentValidation`
  - `Microsoft.EntityFrameworkCore` + a provider (for demo we use `InMemory`)

## 1) Domain and DbContext
Create your entities and the EF Core context.

```csharp
public sealed class Category
{
    public int Id { get; set; }
    public string Title { get; set; } = string.Empty;
    public List<Product> Products { get; set; } = new();
}

public sealed class Product
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public string Description { get; set; } = string.Empty;
    public decimal Price { get; set; }
    public string Currency { get; set; } = "USD";

    public int CategoryId { get; set; }
    public Category? Category { get; set; }
}

public sealed class AppDbContext : DbContext
{
    public AppDbContext(DbContextOptions<AppDbContext> options) : base(options) { }

    public DbSet<Product> Products => Set<Product>();
    public DbSet<Category> Categories => Set<Category>();
}
```

## 2) Policies and Validators
Define a simple role‑based policy and validators with FluentValidation.

```csharp
using CrudQL.Service.Authorization;
using FluentValidation;

public sealed class ProductPolicy : CrudPolicy<Product>
{
    public ProductPolicy()
    {
        // Support may Read only Id + Name; Admin is unrestricted
        Allow(CrudAction.Read).ForRoles("Support").ForFields(p => p.Id, p => p.Name);
        Allow(CrudAction.Read).ForRoles("Admin");

        // Create allowed for both; Update/Delete restricted to Admin
        Allow(CrudAction.Create).ForRoles("Admin", "Support");
        Allow(CrudAction.Update).ForRoles("Admin");
        Allow(CrudAction.Delete).ForRoles("Admin");
    }
}

public sealed class ProductCreateValidator : AbstractValidator<Product>
{
    public ProductCreateValidator()
    {
        RuleFor(x => x.Name).NotEmpty().MaximumLength(120);
        RuleFor(x => x.Price).GreaterThanOrEqualTo(0);
        RuleFor(x => x.Currency).NotEmpty();
    }
}

public sealed class ProductUpdateValidator : AbstractValidator<Product>
{
    public ProductUpdateValidator()
    {
        RuleFor(x => x.Price).GreaterThan(0);
    }
}

public sealed class ProductDeleteValidator : AbstractValidator<Product>
{
    public ProductDeleteValidator()
    {
        // example constraint: only cheap products can be deleted
        RuleFor(x => x.Price).LessThan(500);
    }
}

// Optional: validate Read filters
using System.Text.Json;
using CrudQL.Service.Validation;

public sealed class ProductReadFilterValidator : AbstractValidator<CrudFilterContext>
{
    public ProductReadFilterValidator()
    {
        RuleFor(x => x).Custom((ctx, result) =>
        {
            if (!ctx.Filter.HasValue) return;
            if (ContainsNegativePrice(ctx.Filter.Value))
            {
                result.AddFailure("filter", "Price filters must be non‑negative.");
            }
        });
    }

    private static bool ContainsNegativePrice(JsonElement element)
    {
        if (element.ValueKind == JsonValueKind.Object)
        {
            if (element.TryGetProperty("field", out var f) &&
                f.ValueKind == JsonValueKind.String &&
                string.Equals(f.GetString(), "price", StringComparison.OrdinalIgnoreCase) &&
                element.TryGetProperty("value", out var v) && v.ValueKind == JsonValueKind.Number &&
                v.TryGetDecimal(out var d) && d < 0)
            {
                return true;
            }

            foreach (var prop in element.EnumerateObject())
            {
                if (prop.Value.ValueKind is JsonValueKind.Object or JsonValueKind.Array &&
                    ContainsNegativePrice(prop.Value)) return true;
            }
            return false;
        }

        if (element.ValueKind == JsonValueKind.Array)
        {
            foreach (var item in element.EnumerateArray())
            {
                if (ContainsNegativePrice(item)) return true;
            }
        }

        return false;
    }
}
```

## 3) Program.cs — Wiring CRUD‑QL
Register EF Core, CRUD‑QL, policies, validators, and allowed includes. For demo purposes, use the InMemory provider.

```csharp
using CrudQL.Service.DependencyInjection;
using CrudQL.Service.Configuration;
using Microsoft.EntityFrameworkCore;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddAuthentication("Bearer").AddJwtBearer();
builder.Services.AddAuthorization();

builder.Services.AddDbContext<AppDbContext>(o => o.UseInMemoryDatabase("catalog"));

builder.Services.AddCrudQl()
    .AddEntity<Product>(cfg =>
    {
        cfg.UsePolicy(new ProductPolicy());
        cfg.UseValidator(new ProductCreateValidator());
        cfg.UseValidator(new ProductUpdateValidator(), CrudAction.Update);
        cfg.UseValidator(new ProductDeleteValidator(), CrudAction.Delete);
        cfg.UseFilterValidator(new ProductReadFilterValidator());

        // Allow nested select of navigation(s)
        cfg.AllowInclude("category");                 // open to everyone
        cfg.AllowInclude("category.products", "Admin"); // deeper path restricted to Admin
    })
    .AddEntity<Category>()
    .AddEntitiesFromDbContext<AppDbContext>();

var app = builder.Build();
app.UseAuthentication();
app.UseAuthorization();

// Seed demo data
using (var scope = app.Services.CreateScope())
{
    var db = scope.ServiceProvider.GetRequiredService<AppDbContext>();
    if (!db.Categories.Any())
    {
        var peripherals = new Category { Title = "Peripherals" };
        var office = new Category { Title = "Office" };
        db.Categories.AddRange(peripherals, office);
        db.Products.AddRange(
            new Product { Name = "Keyboard Pro", Description = "Low profile", Price = 430.0m, Currency = "USD", Category = peripherals },
            new Product { Name = "Mouse Pro", Description = "Wireless", Price = 129.9m, Currency = "USD", Category = peripherals },
            new Product { Name = "Notebook Stand", Description = "Aluminum", Price = 79.0m, Currency = "USD", Category = office }
        );
        db.SaveChanges();
    }
}

// Expose the single CRUD endpoint
app.MapCrudQl();

app.Run();
```

Notes:
- In production, swap `UseInMemoryDatabase` for your real provider (SQL Server, PostgreSQL, etc.).
- Authorization uses role claims (e.g., `ClaimTypes.Role = Admin` or `Support`).

## 4) Requests and Responses
Below are representative flows with `curl`.

### Create
```bash
curl -X POST http://localhost:5000/crud \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <token>' \
  -d '{
    "entity": "Product",
    "input": { "name": "Desk Mat", "description": "XL", "price": 39.9, "currency": "USD", "categoryId": 1 },
    "returning": ["id", "name", "price", "currency"]
  }'
```
Response (201):
```json
{ "data": { "id": 4, "name": "Desk Mat", "price": 39.9, "currency": "USD" } }
```

### Read (basic)
```bash
curl "http://localhost:5000/crud?entity=Product&select=id&select=name&select=price"
```
Response (200):
```json
{ "data": [ { "id": 1, "name": "Keyboard Pro", "price": 430.0 }, { "id": 2, "name": "Mouse Pro", "price": 129.9 } ] }
```

### Read with filter and nested includes
Request via body (GET with JSON body supported by the service):
```bash
curl -X GET http://localhost:5000/crud?entity=Product \
  -H 'Content-Type: application/json' \
  -d '{
    "entity": "Product",
    "filter": { "and": [ { "field": "price", "op": "gte", "value": 100 } ] },
    "select": ["id", "name", { "category": ["id", "title"] }]
  }'
```
Response (200):
```json
{ "data": [ { "id": 1, "name": "Keyboard Pro", "category": { "id": 1, "title": "Peripherals" } } ] }
```

If a caller requests a non‑allowed include path:
- Response: `422 Unprocessable Entity`
- Body: `{ "message": "Include '<path>' is not allowed for the current user" }`

### Update
```bash
curl -X PUT http://localhost:5000/crud \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <token>' \
  -d '{
    "entity": "Product",
    "condition": { "field": "id", "op": "eq", "value": 2 },
    "update": { "description": "Low latency wireless", "price": 139.9 }
  }'
```
Response (200):
```json
{ "affectedRows": 1 }
```
When no matches: `404 Not Found` with `{ "message": "No entities matched the provided condition" }`.

### Delete
By query string:
```bash
curl -X DELETE "http://localhost:5000/crud?entity=Product&id=4" \
  -H 'Authorization: Bearer <token>'
```
Or body:
```bash
curl -X DELETE http://localhost:5000/crud \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <token>' \
  -d '{ "entity": "Product", "key": { "id": 4 } }'
```
Response (204): no content. If not found: `404` with `{ "message": "Entity '<id>' was not found" }`.

## 5) Authorization and Field Projection
Given the `ProductPolicy`:
- Support can Read only `id` and `name`; other fields are masked on Create/Read when projections apply.
- Admin can Read/Create without field restrictions; Update/Delete are Admin‑only.
- Unauthorized action → `401 Unauthorized` with `User is not authorized to perform <Action> on <Entity>`.

## 6) Validation Failures
Typical `400 Bad Request` responses include:
- `Validation failed` with an `errors` map (e.g., `{ "price": ["GreaterThan(0)"] }`).
- `Unknown fields in payload` if input contains unexpected fields.
- `Payload must be a JSON object` for invalid JSON.

## 7) Production Notes
- Replace InMemory with a real DB provider and migrations.
- Configure JWT issuance so the `role` (or equivalent) claim maps to `ClaimTypes.Role` used by policies.
- Restrict includes with precise paths and roles to prevent over‑fetching.
- Add structured logging around `/crud` for observability.

## What You’ve Built
- A single endpoint powering Create/Read/Update/Delete with validation, authorization, and safe includes — without writing per‑entity controllers.
- A pattern that scales across new entities by adding `AddEntity<T>()` calls and optional per‑entity rules.
