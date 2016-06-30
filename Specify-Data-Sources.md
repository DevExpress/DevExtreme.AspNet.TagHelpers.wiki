## The \<datasource\> Tag

Use the `<datasource>` tag to connect a data-driven widget (such as `dxDataGrid` or `dxChart`) to a data source.

There are currently three main data-binding options available:

### 1. Inline Data ('items' attribute), Read-only

```xml
<datasource items="new[] { Item1, Item2, Item3 }" />
```

The specified collection is serialized into JSON and written to the page markup.

### 2. JSON data from an URL ('url' attribute), Read-only:

```xml
<datasource url="http://example.com/data.json" />
```

or, for [JSONP](https://en.wikipedia.org/wiki/JSONP):

```xml
<datasource url="http://example.com/data.js?callback=?" />
```

### 3. RESTful Controller

```xml
<datasource controller="Northwind" load-action="Products" ... />
```

This option allows to implement full CRUD data sources for any `IEnumerable` / `IQueryable` data. Refer to the [[Connect to Data Using Entity Framework Core]] tutorial for more information.

Supported attributes:

```xml
<datasource controller="Home" 
            load-action="LoadItems"

            update-action="UpdateItem"
            insert-action="InsertItem"
            delete-action="DeleteItem"

            update-method="PUT"
            insert-method="POST"
            delete-method="DELETE"

            key="ItemID"
            on-before-send="function(operation, ajaxSettings) {  }" />
```

## Primary Key

Primary key fields are specified via the `key` attribute. Simple and compound keys are supported:

```xml
<datasource key="ProductID" />
```

```xml
<datasource key="OrderID, ProductID">
```

## Pivot Grid Data Source

The `dxPivotGrid` widget (`<dx-pivot-grid>` tag) uses a special extended data source with additional attributes. See the [PivotGridDataSource topic](http://js.devexpress.com/Documentation/ApiReference/Data_Layer/PivotGridDataSource/) for details.

## Custom Data Sources

To implement any custom client-side data-binding logic, use techniques described in the [[Use JavaScript with Tag Helpers (Event Handlers, Templates, etc)]] and [Custom Sources](http://js.devexpress.com/Documentation/Guide/Data_Layer/Data_Source_Examples/#Custom_Sources) articles.
