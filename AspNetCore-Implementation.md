## Usage

**Step 1 : Install Package**

Install `EasyWeb.AspNetCore` from [Nuget Package](https://www.nuget.org/packages/EasyWeb.AspNetCore/)

**Step 2 : Implementation of Controller**

This namespace includes base controllers for api or mvc controllers.

```csharp
using EasyWeb.AspNetCore.Controllers;

public class YourController : BaseApiController
{
    // Rest of your stuffs.
}
```

**Step 3 : Result**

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
