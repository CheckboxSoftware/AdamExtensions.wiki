## The pages
There are two pages I added to ConfigStudio to make the whole thing working:
* InheritanceViewPage: enables you to view one FieldInheritanceDefinition
* InheritanceSearchPage: enables you to navigate through all FieldInheritanceDefinitions

## InheritanceSummary
The InheritanceSummary is a control used in the InheritanceViewPage that shows the properties of the FieldInheritanceDefinition.

## FieldInheritanceDefinitionProvider 
FieldInheritanceDefinitionProvider inherits DataProvider and is the class that will query ADAM for FieldInheritanceDefinitions. When a field doesn't have an inheritance definition, a dummy item is created that has the IsActive property set to false. I could've chosen here to not return a dummy item, but that would've made that the field wouldn't be visible in the search page. I thought it might be better to show the field with the IsActive set to false than not showing the item.

## FieldInheritanceDefinitionInfo
This class is actually the object I'm showing in the pages and is returned by the data provider. I'm not returning the actual FieldInheritanceDefinition because that object doesn't contain the name of the field nor the data type nor the scope. To make sure I could easily display those in both the view and the search in the most efficient way possible, I created a custom info object that contains both field definition properties as field inheritance definition properties.

## Enabling the pages in the studio
The StudioStartup class is an Adam.Web.Studio.Extensions.StudioExtension. Any class that inherits StudioExtensions can be added to the web.config of a studio. It allows you to configure "things" when the ADAM studio is started up. For this extension, I configure the routes to the two pages:
```c#
const string routePrefix = "FieldInheritance";
Routes.AddPage<InheritanceSearchPage>(routePrefix);
Routes.AddPage<InheritanceViewPage>(routePrefix + "/{id}");
```
As you can see I add two routes:
* I link the page InheritanceSearchPage to the route "FieldInheritance". This means navigating to {ConfigStudio url}/FieldInheritance will kickoff the InheritanceSearchPage.
* I link the page InheritanceViewPage to the route "FieldInheritance/{id}". This means navigating to {ConfigStudio url}/FieldInheritance/my_field_name will show the InheritanceViewPage with the inheritance info of the field my_field_name. You could also use the url {ConfigStudio url}/FieldInheritance/~9ec90143-f303-40dc-bc9c-a4fe00ad0db9 provided that 9ec90143-f303-40dc-bc9c-a4fe00ad0db9 is the ID of an existing field.