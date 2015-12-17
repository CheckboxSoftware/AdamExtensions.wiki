As with every extension in this project you should first run [these installation steps](Getting started).

## Adding the inheritance pages to the menu of ConfigStudio
Typing in the URL manually works fine, but it's always nice to have a menu that you can click on. That way you don't have to remember the URL.
* Browse to the system setting in ConfigStudio
* Navigate to a system setting value called .configStudioMenu
* Edit the setting's system value
* Find the section in the xml that says `<add id="FieldGroups">` (should be studioMenu/groups/add/items/add[@id=FieldManagement]/contexts/add[@id=FieldInheritance)
* After that section add the following xml:
```xml
<add id="FieldInheritance">
  <actions>
    <add id="ViewAll" type="Link" url="" />
  </actions>
</add>
```
* Save this
* Now comes the hard part: As the menu is constructed by calling a web service that returns JSON and your browser caches that JSON, it might be a bit hard to see the change showing up. Try stuff like logging off and clearing your browser's cache.

## Enabling the search box
In the System studio there is a search bar. There you can select the type of object you want to search, followed by a search expression or item name. You can enable this for field inheritance. To do that you can follow these steps:
* Browse to your System studio
* Browse to the system value of the setting called .configStudioSearchContexts
* In the xml of the setting: add the xml below (the search providers are displayed in order, so put it wherever it feels right to you)
```xml
<add id="FieldInheritance" searchProvider="FieldDefinitions" searchTemplate="name = ?" userFriendlyIdentifier="Name">
  <actions>
    <add id="ViewAll" type="Link" url="" />
  </actions>
  <template><![CDATA[ <div class='title'>{= name } ({= label })</div><div><span class='label'>Type</span>{= dataType }</div><div><span class='label'>Scope</span>{= scope }</div> ]]></template>
</add>
```
If you now refresh your page (maybe you'll need to clear your browser's cache) you should be able to select field inheritance definition from your search box. You can now type in the name of the field or use a (field definition based) search expression.

## Adding translations
Although the pages work just fine without the translations, it is nice to see a real label instead of EditPage.Purpose.
* Open a command line on your ADAM server
* Navigate to the ADAM installation folder (by default: c:\program files\ADAM Software\ADAM)
* Run this command:
```
Adam.Core.CommandLine.exe ImportTranslations -?
```
* Using that command line tool, import the translations file you can find in the source path [AdamExtensions/CbxSw.AdamExtensions.ConfigStudio/Products/Inheritance/translations.xml](../blob/master/CbxSw.AdamExtensions.ConfigStudio/Products/Inheritance/translations.xml)