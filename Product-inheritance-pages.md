Using ADAM Products API, you can setup field definition inheritance so that field values from a product in the global catalog is automatically updated on all products in the local catalog.

Unfortunately this information can only be viewed or set via the Products command line tool or via your custom code that will use the Products API.

This ADAM extension, located in the namespace CbxSw.AdamExtensions.ConfigStudio.Products.Inheritance will add pages to System (a.k.a. ConfigStudio) so that the field inheritance can be consulted without having to open up a remote desktop connection to your ADAM server.

Running the [general installation steps](Getting started) enables the pages. Without running additional steps, you can find the inheritance pages by browsing to the home page of ConfigStudio. In the address bar of your browser, add /FieldInheritance (so the url should read this: {ConfigStudio URL}/FieldInheritance).

If you want to make the field inheritance pages available from the menu in ConfigStudio or you want translations to be added, you should go to the [extion's specific installation steps](Product inheritance pages - Installation steps).