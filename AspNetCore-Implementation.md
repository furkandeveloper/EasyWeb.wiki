## Usage

**Step 1 : Install Package**

Install `EasyWeb.AspNetCore` from [Nuget Package](https://www.nuget.org/packages/EasyWeb.AspNetCore/)

**Step 2 : Configuration**

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllersWithViews() // this might be .AddMvc(), .AddControllersWithViews(), or something else which is IMvcBuilder
    .AddEasyWebCore(); // <-- Add this one.
```

**Step 3 : Implementation of Controller**

This namespace includes base controllers for api or mvc controllers.

```csharp
using Applyze.Web.AspNetCore;

public class YourController : BaseApiController
{
    // Rest of your stuffs.
}
```

**Step 4 : Result**

```json
{
  "success": true,
  "key": "OK",
  "data": [
    "Furkan",
    "Enis",
    "Okan",
    "Erol"
  ]
}
```
