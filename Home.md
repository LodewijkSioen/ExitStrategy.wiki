# Welcome to the ExitStrategy Wiki

<p align="center">
  <img src='https://raw.githubusercontent.com/LodewijkSioen/ExitStrategy/master/img/Banner.png' alt='ExitStrategy Logo' />
</p>

## What is ExitStrategy

A set of controls that will help you integrate Asp.net Mvc and Webforms in one project.

## Installing Exitstrategy

Make sure you are on .net 4.5 and Mvc 5. You can get the package from [Nuget](http://www.nuget.org/packages/ExitStrategy.ForWebforms)

    PM> Install-Package ExitStrategy.ForWebforms -Pre

Or follow the instructions for [manual installation](Installation)

## Using ExitStrategy

Simply use the controls in your webforms pages:

````aspnet
<mvc:Partial PartialViewName="Header" runat="server"/>
````

## Further Reading

- [How to add MVC to a Webforms project](AddMvcToWebforms)
- [Install ExitStrategy](Installation)
- [Using the ExitStrategy Controls](UsingExitStrategyControls)
- [Routing](Routing)
- [Modelbinding](Modelbinding)
- [Bundling and Minification](BundlingAndMinification)

## Disclaimer
I'm not using this in production code. At the moment this is nothing more than a proof of concept that got out of hand.
