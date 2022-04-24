## Summary

All standard events found in api projects are included in this package.
You can open an issue for missing standards.

**Step 1 : Install Package**

Install `EasyWeb.AspNetCore.Standarts` from [Nuget](https://www.nuget.org/packages/EasyWeb.AspNetCore.Standarts/)

**Step 2 : Configuration**

```csharp
builder.Services.ConfigureWebApiStandarts(); // <--- Add this one.
```

**Result**

When you use the EasyWeb.AspNetCore.Standarts library, the following operations are automatically configured.

- HttpContext services are configured
- Memory Cache
- Response Caching
- Api Versioning


