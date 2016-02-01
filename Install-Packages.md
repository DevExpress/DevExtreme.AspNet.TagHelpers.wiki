
## Bower (DevExtreme Libraries)

Use the "Manage Bower Packages..." window in Visual Studio or edit the **bower.json** file manually:

    "dependencies": {
        . . .
        "devextreme": "15.2.5",
        "devextreme-aspnet-data": "~1.0.0"
    }
    
`devextreme` - contains DevExtreme libraries (scripts, styles, images)  
`devextreme-aspnet-data` - a little helper library required for data-binding

## NuGet (TagHelpers Package)
	
Use the "Manage NuGet Packages..." window in Visual Studio or edit the **projest.json** file manually:

    "dependencies": {
        . . .
        "DevExtreme.AspNet.TagHelpers": "15.2.5-rc1-*"
    }

---

**NOTE:** Make sure to use matching versions of NuGet and Bower packages.

---

## Add JavaScript and CSS References to Razor Layout
		
Add the following lines to the layout view (typically **~/Views/Shared/_Layout.cshtml**):

```html
<script src="~/lib/jquery/dist/jquery.min.js"></script>
<script src="~/lib/globalize/lib/globalize.js"></script>
<script src="~/lib/devextreme/js/dx.all.js"></script>
<script src="~/lib/devextreme-aspnet-data/js/dx.aspnet.data.js"></script>

<link rel="stylesheet" href="~/lib/devextreme/css/dx.common.css" />
<link rel="stylesheet" href="~/lib/devextreme/css/dx.light.compact.css" />
```
		
Read more about the ~/lib directory and managing client-side dependencies with Gulp in the Scott Hanselman's article
[Control how your bower packages are installed with a gulpfile in ASP.NET 5](http://www.hanselman.com/blog/ControlHowYourBowerPackagesAreInstalledWithAGulpfileInASPNET5.aspx)

For a complete description of available JavaScript and CSS files, refer to the [DevExtreme Packages](http://js.devexpress.com/Documentation/Guide/Common/DevExtreme_Packages) article.	 	
	
## Register DevExtreme TagHelpers Assembly and Namespace

Add the following lines to the **~/Views/_ViewImports.cshtml** file:
	
```c#
@using DevExtreme.AspNet.TagHelpers
@addTagHelper "*, DevExtreme.AspNet.TagHelpers"
```
