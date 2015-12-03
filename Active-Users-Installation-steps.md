# Getting the widget to show on the System home page
To install the widget in your ConfigStudio, you should:
* browse to ConfigStudio
* click "Guides - Widgets"
* on the left hand side, click "System"
* in the "Registered widgets in System studio" section, click edit
 * in the dialog click on "Source editor"
 * in the xml add this:
```xml
<add name="ActiveUsers" type="CbxSw.AdamExtensions.ConfigStudio.Widgets.LoggedOnUsers.LoggedOnUsersWidget, CbxSw.AdamExtensions.ConfigStudio" maxItems="4" />
```
 * click "Save"
* in the "Configure the System studio home page" section:
 * click edit
 * in the dialog:
  * click add widget
  * from the drop down select "ActiveUsers"
  * adjust positioning and size to your needs (usually I tend to copy the size from the other widgets)
  * click "Save"
* navigate to the home page of the System studio
Now your ActiveUsers widget should be visible.

# Dotting the i's and crossing the t's
You'll have noticed the title of your widget is "ActiveUsers.Title". You'll probably want to change that so it says something more useful. To do that, you should follow these steps:
* in system studio add a translation:
 * Studio is "CbxSw.AdamExtensions.ConfigStudio"
 * Module is "Widgets"
 * Name is "ActiveUsers.Title"
 * Translations: well whatever you feel makes sense for a title of this widget
* in system studio add another translation:
 * Studio is "CbxSw.AdamExtensions.ConfigStudio"
 * Module is "Widgets"
 * Name is "ActiveUsers.EmptyText"
 * Translations: well whatever you feel makes sense for when there are no active users