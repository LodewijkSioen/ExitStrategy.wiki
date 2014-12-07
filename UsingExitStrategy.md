Using ExitStrategy to share even more concepts
----------------------------------------------

Install ExitStrategy with Nuget:

    PM> Install-Package ExitStrategy.ForWebforms -Pre

Add the following elements to your Web.config:

In system.web\pages\controls:
````xml
<add assembly="ExitStrategy.ForWebforms" namespace="ExitStrategy.ForWebforms" tagPrefix="mvc" />
````
This will give you access to the WebControls ExitStrategy provides.

In system.web\compilation:
````xml
<add expressionPrefix="Object" type="ExitStrategy.ForWebforms.ObjectExpressionBuilder, ExitStrategy.ForWebforms, Version=1.0.0.0, Culture=neutral" />
````
This will enable the [New Object Expression](SharingMvcViews) on your Webfroms pages.

There is an example of a web.config [in the testwebsite](https://github.com/LodewijkSioen/ExitStrategy/blob/master/src/TestWebsite/Web.config)