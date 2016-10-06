# OWIN Web API Starter Template

This is a Visual Studio template that provides main functionality that I think most of us implement while creating new Web API using OWIN.

Included functionalities:
* CORS
* Bad route handling
* Web API exception handling
* Web API exception logging.
* Autofac
* Formatters
* Routes

### CORS

Allowed origins can be set in Web.config by default template will set it to: "*", but you should change it to
list of concrete origins:

    `<add key="cors" value="http://mysite.com;http://mysite2.com" />`

### Formatters

Default formatter is JSON with camel case (XML formatter has been removed).
You can edit formatter configuration in [FormatterConfig](https://github.com/MirzaMerdovic/WebApiStartTemplate/blob/master/WebApiStarter/WebApiStarter.Template/App_Start/FormatterConfig.cs).

### Routes

Usage of [route attributes](https://www.asp.net/web-api/overview/web-api-routing-and-actions/attribute-routing-in-web-api-2) has been enabled.

"NotFound" route has been setup in order to stop bad routes to bubble to browser.

"Index" route has been setup in order to make home URL not become a bad route, if you are planning to setup something fancy or use [Swashbuckle](https://github.com/domaindrivendev/Swashbuckle), or Web API Help Pages, or whatever just delete this line from [RouteConfig](https://github.com/MirzaMerdovic/WebApiStartTemplate/blob/master/WebApiStarter/WebApiStarter.Template/App_Start/RouteConfig.cs).

    `configuration.Routes.MapHttpRoute(
                name: "Index",
                routeTemplate: "",
                defaults: new {controller = "Home", action = "Index"}
    );`

### Exception Logging and Handling

Web API provides means to log and handler its exception through: [IExceptionLogger](https://msdn.microsoft.com/en-us/library/system.web.http.exceptionhandling.iexceptionlogger%28v=vs.118%29.aspx?f=255&MSPPError=-2147217396) and [IExceptionHandler](https://msdn.microsoft.com/en-us/library/system.web.http.exceptionhandling.iexceptionhandler(v=vs.118).aspx) interfaces.

You can find their implementations under: [ApiExceptionLogger](https://github.com/MirzaMerdovic/WebApiStartTemplate/blob/master/WebApiStarter/WebApiStarter.Template/App_Start/ApiExceptionLogger.cs) and [ApiExceptionHandler](https://github.com/MirzaMerdovic/WebApiStartTemplate/blob/master/WebApiStarter/WebApiStarter.Template/App_Start/ApiExceptionHandler.cs).

Note: You will need to provide logging provider in ApiExceptionLogger or nothing will be logged. I didn't want to implement a concrete one since they are easy to implement and everyone has their own favorite.

### Autofac

I used Autofac because I like it the most, and most of DI providers have similar usage so it won't be a big issue to replace it with one that you like better, and for people who are new to DI containers it might be a great help.

Upon installation of template you will have Autofac wired with Web API. 
Regarding component registration API controllers will be registered, but all other types will need to be added under [AutofacConfig](https://github.com/MirzaMerdovic/WebApiStartTemplate/blob/master/WebApiStarter/WebApiStarter.Template/App_Start/AutofacConfig.cs)

### VSIX download link

VSIX installer can be downloaded [here](https://visualstudiogallery.msdn.microsoft.com/5106925f-d201-452a-97f0-4dfa8c68474c)

### Future work and issues

Template currently works only with VS 2015, but I a plan to make ti available for VS 2013 in short future.