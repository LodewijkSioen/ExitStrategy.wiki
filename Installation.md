# Installation

## Using Nuget

Install ExitStrategy with Nuget:

    PM> Install-Package ExitStrategy.ForWebforms -Pre

Your web.config file will automagically be updated by Nuget.

## Manual Installation

Reference ```ExitStrategy.ForWebforms.dll``` from the Nuget package add the following elements to your ```Web.config```:

In system.web\pages\controls:
````xml
<add assembly="ExitStrategy.ForWebforms" namespace="ExitStrategy.ForWebforms" tagPrefix="mvc" />
````
This will give you access to the WebControls ExitStrategy provides.

In system.web\compilation\expressionBuilders:
````xml
<add expressionPrefix="new" type="ExitStrategy.ForWebforms.NewObjectExpressionBuilder, ExitStrategy.ForWebforms" />
````
This will enable the [New Object Expression](UsingExitStrategyControls) on your Webfroms pages.

There is an example of a web.config [in the testwebsite](https://github.com/LodewijkSioen/ExitStrategy/blob/master/src/TestWebsite/Web.config)