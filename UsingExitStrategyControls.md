Using ExitStrategy: Sharing Mvc views with Webforms pages
---------------------------------------------------------
ExitStrategy gives you access to your Mvc views on your Webforms pages. There are three controls for this:

 - The Partial control: functionally equivalent to [Html.Partial](http://msdn.microsoft.com/en-us/library/system.web.mvc.html.partialextensions%28v=vs.118%29.aspx)
 - The DisplayFor control: functionally equivalent to [Html.DisplayFor](http://msdn.microsoft.com/en-us/library/system.web.mvc.html.displayextensions%28v=vs.118%29.aspx)
 - The EditorFor Control: functionally equivalent to [Html.EditorFor](http://msdn.microsoft.com/en-us/library/system.web.mvc.html.editorextensions%28v=vs.118%29.aspx)

Partial Control
---------------
You can specify the name of the view with the ``PartialViewName`` propery:

````aspx-cs
<mvc:Partial PartialViewName="Header" runat="server"/>
````

Editor and Display Control
--------------------------
There controls need three sets of data: a Model, a viewname and additional view data. You can provide these using the following methods:

 - The model: Using standard Webforms Modelbinding. So either use the ``SelectMethod``, a ``DataSource`` or the ``DataSource`` property.
 - The View: Can be set with the ``TemplateName`` property on the control.
 - Additional View Data: By setting the ``AdditionalViewData`` propery on the control. You can set this easely with the ``new`` expression.

For example:

````aspx-cs
<mvc:Editor ID="ModelBoundEditor" SelectMethod="GetModel" TemplateName="Table" AdditionalViewData='<%$new: {htmlAttributes = new {@class = "form-control"},} %>' runat="server" />
````