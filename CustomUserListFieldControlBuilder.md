# The problem
An ADAM partner asked the question ["Can we also make the User List (User Lookup control) configurable as well?"](http://talkback.adamsoftware.net/topics/824-user-management-page-add-possibility-to-search-by-actual-name-and-not-only-by-mail-or-user-name/#comment-889). The answer is yes!

# Data setup
To make this sample code work, we first need a user field called UserFullName. That field contains the full name of a user. In my case my username could be DeclercqN but my full name is "Nik De Clercq".
Next to that we will also make a UserListField that will link a user to his/her manager. We'll also scope that field User Global.

# FieldControlBuilder
ADAM uses FieldControlBuilder (singleton) instances to decide how fields are shown in the ADAM UI. These implementations of the abstract class FieldControlBuilder make sure that a text field looks like a text box and a single select option list field looks like a drop down. It also makes a UserListField a SearchListEditor that allows you to search for a user in a popup dialog. The SearchListEditor has a property called SearchTemplate. It is almost a search expression, except that it has a ? to help you put the user input wherever you need it to be in the search expression. OOB the SearchTemplate for user list fields is: name=?

# Overriding the OOB FieldControlBuilder
So what we need to do is create a FieldControlBuilder that will override the OOB ExtendedUserListFieldControlBuilder and set a more meaningful search template. We do that in this class: [CustomUserListFieldControlBuilder](https://github.com/CheckboxSoftware/AdamExtensions/blob/master/CbxSw.UserFullName/ControlBuilder/CustomUserListFieldControlBuilder.cs).

# Registering a startup script
Now we have class that can modify the OOB behavior of ADAM, but we still need to tell ADAM to use that FieldControlBuilder. To do that we need to add a little startup code. We do that in the web.config of our System studio in the /configuration/adam.web.studio section:
```xml
<studioExtensions>
  <providers>
	<add type="CbxSw.UserFullName.Startup, CbxSw.UserFullName" />
  </providers>
</studioExtensions>
```
Make sure your CbxSw.UserFullName.dll is in the bin folder of the System studio and you are ready to go.