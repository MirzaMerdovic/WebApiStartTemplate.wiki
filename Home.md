# OWIN Web API Starter Template

This is a Visual Studio template that provides main functionality that I think many of us implement while creating new Web API using OWIN.
***
> If you would like starter template for ASPNET.CORE please look into [this](https://github.com/MirzaMerdovic/DotNetCore-Starter).
***


Included functionalities:
* CORS
* Web API exception handling
* Web API exception logging.
* Autofac
* Formatters
* Routes

### Known Issues
After install template won't be located under the "Web" group, but you can find it under "All" all by searching it by the name.
![](https://github.com/MirzaMerdovic/WebApiStartTemplate/blob/master/WebApiStarter/Documents/HowToFindTemplate.png)

### CORS

Allowed origins can be set in Web.config by default template will set it to: "*", but you should change it to
list of concrete origins:

    `<add key="cors" value="http://mysite.com;http://mysite2.com" />`

### Formatters

Default formatter is JSON with camel case (XML formatter has been removed).
You can edit formatter configuration in [FormatterConfig](https://github.com/MirzaMerdovic/WebApiStartTemplate/blob/master/WebApiStarter/WebApiStarter.Template/App_Start/FormatterConfig.cs).

In case you are going to work with files this might come in handy: https://github.com/iLexDev/ASP.NET-WebApi-MultipartDataMediaFormatter because Web API doesn't have a built in support for this like Asp.MVC does through HttpPostedFileBase.

### Routes

Usage of [route attributes](https://www.asp.net/web-api/overview/web-api-routing-and-actions/attribute-routing-in-web-api-2) has been enabled.

You cane also find some basic routing examples in [TestController](https://github.com/MirzaMerdovic/WebApiStartTemplate/blob/master/WebApiStarter/WebApiStarter.Template/Controllers/TestController.cs)

### Exception Logging and Handling

Web API provides means to log and handle its exception through: [IExceptionLogger](https://msdn.microsoft.com/en-us/library/system.web.http.exceptionhandling.iexceptionlogger%28v=vs.118%29.aspx?f=255&MSPPError=-2147217396) and [IExceptionHandler](https://msdn.microsoft.com/en-us/library/system.web.http.exceptionhandling.iexceptionhandler(v=vs.118).aspx) interfaces.

You can find their implementations under: [ApiExceptionLogger](https://github.com/MirzaMerdovic/WebApiStartTemplate/blob/master/WebApiStarter/WebApiStarter.Template/App_Start/ApiExceptionLogger.cs) and [ApiExceptionHandler](https://github.com/MirzaMerdovic/WebApiStartTemplate/blob/master/WebApiStarter/WebApiStarter.Template/App_Start/ApiExceptionHandler.cs).

Note: You will need to provide logging provider in [ApiExceptionLogger](https://github.com/MirzaMerdovic/WebApiStartTemplate/blob/master/WebApiStarter/WebApiStarter.Template/App_Start/ApiExceptionLogger.cs)or nothing will be logged. I didn't want to implement a concrete one since they are easy to implement and everyone has their own favorite.

### Autofac

I used [Autofac](https://autofac.org/) because I like it the most, and most of DI providers have similar usage so it won't be a big issue to replace it with one that you like better, and for people who are new to DI containers it might be a great help.

Upon installation of template you will have [Autofac](https://autofac.org/) wired with Web API. 
Regarding component registration API controllers will be registered, but all other types will need to be added under [AutofacConfig](https://github.com/MirzaMerdovic/WebApiStartTemplate/blob/master/WebApiStarter/WebApiStarter.Template/App_Start/AutofacConfig.cs)

### Visual Studio Version Support

Template currently works on: VS 2015-2017 (Community and above).

### VS Gallery Link

VSIX installer can be downloaded [here](https://visualstudiogallery.msdn.microsoft.com/5106925f-d201-452a-97f0-4dfa8c68474c)