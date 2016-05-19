## Ensure that EF Core Dependencies and Tools are Installed

To use Entity Framework Core with SQL Server and scaffolding, make sure that the project.json file contains the following entries:

```json
{
    "dependencies": {
        "Microsoft.AspNetCore.Diagnostics.EntityFrameworkCore": "1.0.0-rc2-final",
        "Microsoft.EntityFrameworkCore.SqlServer": "1.0.0-rc2-final",
        "Microsoft.EntityFrameworkCore.Tools": {
            "version": "1.0.0-preview1-final",
            "type": "build"
        }
    },

    "tools": {
        "Microsoft.EntityFrameworkCore.Tools": {
            "version": "1.0.0-preview1-final",
            "imports": [
                "portable-net45"
            ]
        }
    }
}
```

## Generate EF Core Data Classes from an Existing Database

Open a command prompt (cmd or PowerShell) at the project root directory and execute the following command:

    dotnet ef dbcontext scaffold CONNECTION_STRING PROVIDER -a -c CONTEXT_CLASS -o OUTPUT_DIR

Substitute `CONNECTION_STRING`, `PROVIDER`, `CONTEXT_CLASS`, `OUTPUT_DIR` placeholders with required values.

For example, the command below generates a model for the well-known [Northwind database](https://northwinddatabase.codeplex.com) running on a local SQL Server Express instance:

    dotnet ef dbcontext scaffold "Data Source=.\SQLEXPRESS; Initial Catalog=NORTHWND; Integrated security=True" EntityFramework.MicrosoftSqlServer -a -c NorthwindContext -o Models\Northwind

New files should appear in the Models\Northwind directory.

## Register a Database Context in the Startup Class

Add the following line at the end of the `ConfigureServices` method of the `Startup` class:

```c#
public void ConfigureServices(IServiceCollection services) {
    . . .
    
    services
        .AddEntityFrameworkSqlServer()
        .AddDbContext<NorthwindContext>();
}
```

## Add an MVC Action to Serve Data in a RESTful Way

Add a new Controller class, and inject the `NorthwindContext` via the constructor as follows:

```c#
public class NorthwindController : Controller {
    NorthwindContext _nwind;

    public NorthwindController(NorthwindContext nwind) {
        _nwind = nwind;
    }
}
```

**NOTE.** The use of [Dependency Injection](https://docs.asp.net/en/latest/fundamentals/dependency-injection.html) is not only convenient but also guarantees proper lifetime of objects.

DevExtreme TagHelpers take advantage of the [DevExtreme.AspNet.Data library](https://www.nuget.org/packages/DevExtreme.AspNet.Data/) which makes possible creating RESTful data end-points compatible with DevExtreme widgets, literally with a single line of code.

For example, the following code is enough to expose the `Orders` collection for read-only access:

```c#
[HttpGet]
public IActionResult Orders([DataSourceLoadOptions] DataSourceLoadOptions loadOptions) {
    return DataSourceLoadResult.Create(_nwind.Orders, loadOptions);
}
```

**NOTE.** The `[DataSourceLoadOptions]` attribute is used as a temporary workaround for [an issue in MVC6 RC2](https://github.com/aspnet/Mvc/issues/4652). It will not be needed when the fix is released.

## Full CRUD

To support all CRUD operations, add three more actions:

```c#
[HttpPut]
public IActionResult UpdateOrder(int key, string values) {
    var order = _nwind.Orders.First(o => o.OrderID == key);
    JsonConvert.PopulateObject(values, order);

    if(!TryValidateModel(order))
        return BadRequest(GetFullErrorString());

    _nwind.SaveChanges();

    return Ok();
}

[HttpPost]
public IActionResult InsertOrder(string values) {
    var order = new Order();
    JsonConvert.PopulateObject(values, order);

    if(!TryValidateModel(order))
        return BadRequest(GetFullErrorString());


    _nwind.Orders.Add(order);
    _nwind.SaveChanges();

    return Ok();
}

[HttpDelete]
public void DeleteOrder(int key) {
    var order = _nwind.Orders.First(o => o.OrderID == key);
    _nwind.Orders.Remove(order);
    _nwind.SaveChanges();
}

string GetFullErrorString() {
    var messages = new List<string>();

    foreach(var entry in ModelState.Values) {
        foreach(var error in entry.Errors)
            messages.Add(error.ErrorMessage);
    }

    return String.Join(" ", messages);
}
```

Of course, instead of using the `JsonConvert.PopulateObject` utility (a part of the Newtonsoft.Json package), it is possible to implement any custom logic for data editing.

## Data-Bind DevExtreme Widgets

Use the `<datasource>` tag to specify controller and action names, and the primary key field:

```xml
<dx-data-grid>
    <datasource controller="Northwind" load-action="Orders" 
                key="OrderID" 
                insert-action="InsertOrder" 
                update-action="UpdateOrder" 
                delete-action="DeleteOrder" />    
</dx-data-grid>
```

## Example

A complete example is available in the `Samples` demo project:

* [Samples/Model/Northwind](https://github.com/DevExpress/DevExtreme.AspNet.TagHelpers/tree/master/Samples/Models/Northwind)
* [Samples/Controllers/NorthwindController.cs](https://github.com/DevExpress/DevExtreme.AspNet.TagHelpers/blob/master/Samples/Controllers/NorthwindController.cs)
* [Samples/Views/Widgets/DataGrid.cshtml](https://github.com/DevExpress/DevExtreme.AspNet.TagHelpers/blob/master/Samples/Views/Widgets/DataGrid.cshtml)

## See Also

* [[Specify Data Sources]] 
