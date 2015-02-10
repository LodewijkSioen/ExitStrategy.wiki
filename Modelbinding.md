Semi-Shared concept: Modelbinding
----------------------------
Unlike [Routing](routing), Modelbinding is not shared between Webforms and Mvc. For Mvc, you can find all the classes and interfaces in the [```System.Web.Mvc```](https://msdn.microsoft.com/en-us/library/system.web.mvc%28v=vs.118%29.aspx) namespace and for Webforms they live in [```System.Web.Modelbinding```](https://msdn.microsoft.com/en-us/library/system.web.modelbinding%28v=vs.110%29.aspx). At first glance they look and operate the same, but they are two completly separate implementations.

For example: Both namespaces contain an ```IModelBinder``` interface ([Webforms](https://msdn.microsoft.com/en-us/library/system.web.modelbinding.imodelbinder%28v=vs.110%29.aspx)|[Mvc](https://msdn.microsoft.com/en-us/library/system.web.mvc.imodelbinder%28v=vs.118%29.aspx)). Their signature differ and they need to be registered to 

```
System.Web.Mvc.ModelBinders.Binders.Add(modelType, ModelBinderImplForMvc);
System.Web.ModelBinding.ModelBinderProviders.Providers.RegisterBinderForType(modelType, ModelBinderImplForWebforms);
```

ExitStrategy will help you bridge the two parallel implementations. See [Advanced Modelbinding](AdvancedModelbinding) for more info.

However, you _can_ use the attributes from ```System.ComponentModel``` to decorate your classes and they will work in both Webforms Modelbinding and Mvc Modelbinding.