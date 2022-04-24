## Summary

`EasyWeb.AspNetCore.Filters` validates all request data transfer objects at endpoint level.

**Step 1 : Install Package**

Install `EasyWeb.AspNetCore.Filters` from [Nuget](https://www.nuget.org/packages/EasyWeb.AspNetCore.Filters/)

**Step 2 : Configuration**

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllersWithViews() // this might be .AddMvc(), .AddControllersWithViews(), or something else which is IMvcBuilder
    .AddEasyWebCore(); // <-- Add this one.
```

**Result**

```json
{
  "success": false,
  "key": "ModelState",
  "data": {
    "Name": [
      "The Name field is required."
    ],
    "Surname": [
      "The Surname field is required."
    ]
  },
  "message": "The Name field is required.\nThe Surname field is required.",
  "isUserFriendlyMessage": false
}
```