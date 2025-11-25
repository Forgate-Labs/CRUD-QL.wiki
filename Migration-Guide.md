# Migration Guide

This guide helps you migrate from older versions of CRUD-QL to the latest version with the new policy API.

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

### 3. Explicit Field Access with ForAllFields

**Change**: When allowing unrestricted field access for Read or Create, you must now explicitly call `.ForAllFields()`.

**Before** (implicit full access):
```csharp
Allow(CrudAction.Read).ForRoles("Admin");  // Implicitly allowed all fields
```

**After** (explicit full access):
```csharp
AllowRead("Admin").ForAllFields();  // Explicitly allow all fields
```

**Or with restricted fields**:
```csharp
AllowRead("Support").ForFields(p => p.Id, p => p.Name);  // Only specific fields
AllowRead("Admin").ForAllFields();  // All fields
```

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
        AllowRead("Admin");
        AllowCreate("Admin");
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
