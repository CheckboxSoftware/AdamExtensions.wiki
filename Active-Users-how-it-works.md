# The design
The widget itself (LoggedOnUsersWidget.cs) doesn't do nothing much on the server side. All the work is done in JavaScript on the client (LoggedOnUserWidget.js). But the JavaScript can't talk to ADAM directly. Therefore we created a plugin that will serve as an JSON web API (LoggedOnUsersPlugin.cs).

# Registering the LoggedOnUsersPlugin
ADAM doesn't scan your dll's looking for plugins it might be able to use. Instead, you have to foresee some code that will register your plugin to ADAM. If you don't do that, you'll not be able to call the plugin using the standard ADAM JavaScripts.
Because we want our Plugin to be registered with ADAM before we actually call the plugin, we register the Plugin in the Startup class (Startup.cs). There you will find this line of code:
```
CustomSearchPlugins.Register();
```
In fact the CustomSearchPlugins is a class I'm using to register all search plugins, the LoggedOnUserPlugin but all other search plugins we'll need in the future.