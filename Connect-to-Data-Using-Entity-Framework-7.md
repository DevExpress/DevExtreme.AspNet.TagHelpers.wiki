## Generate EF7 Data Classes from an Existing Database

Open a command prompt (cmd or PowerShell) at the project root directory and execute the following command:

    dnx EntityFramework.Commands dbcontext scaffold CONNECTION_STRING PROVIDER -a -c CONTEXT_CLASS -o OUTPUT_DIR

Use the required values instead of the `CONNECTION_STRING`, `PROVIDER`, `CONTEXT_CLASS`, `OUTPUT_DIR` placeholders. For example, to generate a model for the well-known Northwind database (can be downloaded from https://northwinddatabase.codeplex.com) running on the local SQL Server Express instance:

    dnx EntityFramework.Commands dbcontext scaffold "Data Source=.\SQLEXPRESS; Initial Catalog=NORTHWND; Integrated security=True" EntityFramework.MicrosoftSqlServer -a -c NorthwindContext -o Models\Northwind

(You may need to add the 'EntityFramework.MicrosoftSqlServer' package to the `dependencies` block of the project.json file)

New files should appear in the Models\Northwind directory.

## Register a Database Context in the Startup Class

Add the following line at the end of the `ConfigureServices` method of the `Startup` class:

```c#
public void ConfigureServices(IServiceCollection services) {
    . . .
    
    services.AddEntityFramework().AddDbContext<NorthwindContext>();
}
```

## Add an MVC Action to Serve Data in a RESTful Way

Use an existing controller or create a new one, and inject the `NorthwindContext` via the constructor as follows:

```c#
public class NorthwindController : Controller {
    NorthwindContext _nwind;

    public NorthwindController(NorthwindContext nwind) {
        _nwind = nwind;
    }
}
```

The use of [Dependency Injection](https://docs.asp.net/en/latest/fundamentals/dependency-injection.html) is not only convenient but also guarantees proper lifetime of objects.

DevExtreme TagHelpers take advantage of the [DevExtreme.AspNet.Data library](https://github.com/DevExpress/DevExtreme.AspNet.Data) which makes possible creating RESTful data end-points compatible with DevExtreme widgets, literally with a single line of code.

For example, the following code is enough to expose the `Orders` collection for read-only access:

```c#
[HttpGet]
public IActionResult Orders(DataSourceLoadOptions loadOptions) {
    return DataSourceLoadResult.Create(_nwind.Orders, loadOptions);
}
```

## Full CRUD

To support all CRUD operations, add three more actions:

```c#
[HttpPut]
public void UpdateOrder(int key, string values) {
    var order = _nwind.Orders.First(o => o.OrderID == key);
    JsonConvert.PopulateObject(values, order);
    _nwind.SaveChanges();
}

[HttpPost]
public void InsertOrder(string values) {
    var order = new Models.Northwind.Orders();
    JsonConvert.PopulateObject(values, order);
    _nwind.Orders.Add(order);
    _nwind.SaveChanges();
}

[HttpDelete]
public void DeleteOrder(int key) {
    var order = _nwind.Orders.First(o => o.OrderID == key);
    _nwind.Orders.Remove(order);
    _nwind.SaveChanges();
}
```

Of course, instead of using the `JsonConvert.PopulateObject` utility (part of the Newtonsoft.Json package), it is possible to implement any custom logic for loading and editing data entites.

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
