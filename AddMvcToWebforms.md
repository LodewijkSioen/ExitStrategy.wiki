How to add MVC to a Webforms project
------------------------------------

Using Nuget:

    PM> Install-Package Microsoft.AspNet.Mvc

Manually:
 - Get the Mvc binaries (for example using [Nuget Package Explorer](http://npe.codeplex.com/)). You'll need the following binaries:
   - System.Web.Mvc.dll
   - Microsoft.AspNet.WebPages.dll
   - Microsoft.AspNet.Razor.dll
   - Microsoft.Web.Infrastructure.dll
 - Add the following AppSetting to your web.config if you want to use [Webpages](http://www.asp.net/web-pages):
````xml
 <add key="webpages:Enabled" value="true" />
````
TODO: Add Default folders, Add web.config to Views folder