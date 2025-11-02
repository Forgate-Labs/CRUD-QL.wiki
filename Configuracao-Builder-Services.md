# Configuração no Builder.Services

Este guia mostra como habilitar o CRUD-QL no seu projeto ASP.NET Core com EF Core.

## 1) Pacote NuGet
- Instale o pacote `CrudQL.Service` no seu projeto Web/API.

## 2) Registrar serviços
No `Program.cs` (ou `Startup`), configure autenticação/autorização, EF Core e o CRUD-QL:

```csharp
var builder = WebApplication.CreateBuilder(args);

// (Opcional) Autenticação e autorização
builder.Services.AddAuthentication("Bearer").AddJwtBearer();
builder.Services.AddAuthorization();

// EF Core
builder.Services.AddDbContext<AppDbContext>(options =>
{
    // options.UseSqlServer(...); // ou outro provider
});

// CRUD-QL
builder.Services.AddCrudQl()
    .AddEntity<Product>(cfg =>
    {
        // Políticas de autorização e projeção (RBAC/ABAC)
        cfg.UsePolicy(new ProductPolicy());

        // Validadores (FluentValidation)
        cfg.UseValidator(new ProductCreateValidator());
        cfg.UseValidator(new ProductUpdateValidator(), CrudAction.Update);
        cfg.UseValidator(new ProductDeleteValidator(), CrudAction.Delete);

        // Validador de filtro para leituras (opcional)
        // cfg.UseFilterValidator(new ProductReadFilterValidator());

        // Includes permitidos para SELECT aninhado
        cfg.AllowInclude("category");              // aberto para todos
        cfg.AllowInclude("category.products");     // chain mais profundo
        cfg.AllowInclude("category", "catalog-admin"); // restrito a roles
    })
    // Descobrir automaticamente entidades do DbContext
    .AddEntitiesFromDbContext<AppDbContext>();

var app = builder.Build();

app.UseAuthentication();
app.UseAuthorization();

// Mapeia a rota única /crud
app.MapCrudQl();

app.Run();
```

## 3) Como funciona o registro de entidades
- `AddEntity<TEntity>()`: registra a entidade explicitamente e permite configurar política, validadores e includes.
- `AddEntitiesFromDbContext<TContext>()`: varre o `DbContext` e vincula automaticamente `DbSet<TEntity>` à entidade registrada (descoberta automática).

## 4) Políticas de autorização e projeção de campos
Você pode criar uma política herdando de `CrudPolicy<TEntity>` para definir:
- Quem pode executar cada ação (`Create`, `Read`, `Update`, `Delete`).
- Quais campos cada papel pode visualizar no `Read` e `Create` (os demais serão mascarados com um valor de supressão, ex.: `****`).

Exemplo simples de política por papel:

```csharp
public sealed class ProductPolicy : CrudPolicy<Product>
{
    public ProductPolicy()
    {
        // Somente Admin ou Support podem ler; Support vê apenas Id e Nome
        Allow(CrudAction.Read).ForRoles("Support").ForFields(p => p.Id, p => p.Name);
        Allow(CrudAction.Read).ForRoles("Admin");

        // Create liberado para Admin e Support (sem restrição de campos)
        Allow(CrudAction.Create).ForRoles("Admin", "Support");

        // Update/Delete apenas Admin
        Allow(CrudAction.Update).ForRoles("Admin");
        Allow(CrudAction.Delete).ForRoles("Admin");
    }
}
```

## 5) Validações (FluentValidation)
- `UseValidator(IValidator<TEntity>, params CrudAction[])`: valida o payload da entidade no(s) pipeline(s) indicado(s).
- `UseFilterValidator(IValidator<CrudFilterContext>)`: valida o filtro em operações de leitura.

Exemplo de validador de Create:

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

## 6) Includes (joins) no Read
- Cadastre includes com `AllowInclude("path", rolesOpcional...)` no boot.
- Use `select` aninhado na requisição para trazer relações.
- Respostas de erro úteis:
  - `422 Unprocessable Entity` para includes não permitidos.
  - `400 Bad Request` para caminhos inválidos.

Com isso, seu endpoint `/crud` estará pronto para receber `POST`, `GET`, `PUT` e `DELETE` com o dialeto JSON-QL.
