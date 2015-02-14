# Shared Modelbinding

Unlike [Routing](routing), Modelbinding is not shared between Webforms and Mvc. For Mvc, you can find all the classes and interfaces in the [```System.Web.Mvc```](https://msdn.microsoft.com/en-us/library/system.web.mvc%28v=vs.118%29.aspx) namespace and for Webforms they live in [```System.Web.Modelbinding```](https://msdn.microsoft.com/en-us/library/system.web.modelbinding%28v=vs.110%29.aspx). At first glance they look and operate the same, but they are two completly separate implementations.

## Modelvalidation
ExitStrategy provides all the plumbing to share the validation of your models between the two worlds. You can have a Razor view with inline validation on a Webforms page where a [```ValidationSummary```](https://msdn.microsoft.com/en-us/library/system.web.ui.webcontrols.validationsummary%28v=vs.110%29.aspx) Control uses the same data to provide a summary. You can try this on our [demo site](http://exitstrategy.apphb.com/Webforms/ModelBinding/edit/1).

## IModelbinder
Both namespaces contain an ```IModelBinder``` interface ([Webforms](https://msdn.microsoft.com/en-us/library/system.web.modelbinding.imodelbinder%28v=vs.110%29.aspx)|[Mvc](https://msdn.microsoft.com/en-us/library/system.web.mvc.imodelbinder%28v=vs.118%29.aspx)). Their signature differ and they need to be registered in diffrent ways:

```csharp
System.Web.Mvc.ModelBinders.Binders.Add(typeof(DateTime), new MvcDateTimeModelBinder());
System.Web.ModelBinding.ModelBinderProviders.Providers.RegisterBinderForType(typeof(DateTime), new WebformsDateTimeModelBinder());
```

ExitStrategy will help you bridge the two parallel implementations. There is a [```IModelBinder```](https://github.com/LodewijkSioen/ExitStrategy/blob/master/src/ForWebforms/ModelBinding/IModelBinder.cs) interface that combines the two. Classes that implement this interface can be registered to Webforms and Mvc using the [```ModelBinderAdapter```](https://github.com/LodewijkSioen/ExitStrategy/blob/master/src/ForWebforms/ModelBinding/ModelBinderAdapter.cs):

```csharp
 ModelBinderAdapter.AddModelBinder(typeof(DateTime), new SharedDateTimeModelBinder());
```