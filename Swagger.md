## Summary

The `EasyWeb.AspNetCore.Swagger` library provides easy configuration. Just set the Name and Description.

**Step 1 : Install Package**

Install `EasyWeb.AspNetCore.Swagger` from [Nuget](https://www.nuget.org/packages/EasyWeb.AspNetCore/)

**Step 2 : Configuration**

```csharp
builder.Services.ConfigureSwagger(options =>
{
    options.Title = "Demo Service Title";
    options.Description = "Demo Service Description";
});
```
and 

```csharp
app.ApplySwaggerConfiguration();
```

**Step 3 : Api Version**

```csharp
using EasyWeb.AspNetCore.Controllers;

[ApiVersion("1.0")] // or 2.0, 2.1 ...
public class YourController : BaseApiController
{
    // Rest of your stuffs.
}
```

**Result**

![Swagger UI — Mozilla Firefox 2022-04-25 00-01-35](https://user-images.githubusercontent.com/47147484/164996631-8cb4e296-da8f-434c-9dcd-38e0bcade200.gif)
