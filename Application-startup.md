# Starting an application

- [Starting an application](#starting-an-application)
  - [Introduction](#introduction)
    - [Configuration](#configuration)
- [Starting a Console Application](#starting-a-console-application)
  - [Add some business logic](#add-some-business-logic)
- [Starting a Web Application](#starting-a-web-application)
  - [Use settings to configure a web application](#use-settings-to-configure-a-web-application)
  - [Extend a web application](#extend-a-web-application)

## Introduction

Every application has a startup-phase where the behavior of an app in configured. Order in which this takes place matters and also sometimes gets confusing. For example: do you first load your configuration, or do you first setup logging? If something goes wrong with loading configuration, you want to log that information, but if the way your logging is supposed to work comes from the configuration you've got a chicken/egg problem. That's why it is nice to have a base-library take care of all those details for you.

What every application does is the following:

- Create a host-builder (a dotnet core concept wrapping the application)
- Setup the dependency framework
- Setup logging
- Load configuration
- Register services into the DI (services holding your business logic)
- Run some initialization tasks (like creating and seeding an database or making sure a certain folder structure is available at a configured path).
- Run the rest of the application.

This is all taken care of by the `ProgramBase`-class. Specifics for a console application or web application are dealt with in their respective libraries (both derive from `ProgramBase`).

### Configuration

The framework heavily relies on appsettings.json. At a minimum such a file should be present. The framework doesn't use hard-coded configuration (as much as possible) but really early in the startup of the application loads the appsettings.json to determine how the app should behave. For starters, it might be a good idea to add some logging-configuration in there. So the content of the appsettings.json could look like this:

```json
{
  "Serilog": {
    "Using": [ "Serilog.Sinks.Console", "Serilog.Sinks.File" ],
    "MinimumLevel": {
      "Default": "Information",
      "Override": {
        "Microsoft": "Information",
        "System": "Information",
        "Microsoft.EntityFrameworkCore": "Error"
      }
    },
    "WriteTo": [
      { "Name": "Console" },
      {
        "Name": "File",
        "Args": {
          "path": "Logs\\sample-app-.log",
          "rollingInterval": "Day"
        }
      }
    ],
    "Enrich": [ "FromLogContext", "WithMachineName", "WithThreadId" ],
    "Destructure": [
      {
        "Name": "ToMaximumDepth",
        "Args": { "maximumDestructuringDepth": 4 }
      },
      {
        "Name": "ToMaximumStringLength",
        "Args": { "maximumStringLength": 100 }
      },
      {
        "Name": "ToMaximumCollectionCount",
        "Args": { "maximumCollectionCount": 10 }
      }
    ],
    "Properties": {
      "Application": "sample.app"
    }
  }
}
```

# Starting a Console Application

Starting a console application is as simple as deriving your program from `Lens.Core.App.Console.ProgramBase`. This looks like this:

```C#
using Lens.Core.App.Console;
namespace sample.app.console;

public class Program : ProgramBase
{
    static Task Main(params string[] args) => Start(args);
}

```

## Add some business logic

Now this app isn't doing anything yet. We should add some business logic to the application so that is actually does anything (like listening for some event, or use a timer to periodically trigger some logic). This is done adding services, either background services and/or regular services. Background-services are great for living in it's own thread and hosting a timer, but not so good for actual business logic. That business logic should really live inside services (like a PersonService or EmailService). These business logic services can then be injected into the background service where a timer lives (as an example). This way, when the timer ticks, all the backgroundservice needs to do is call the emailservice to chech for new emails.
Registering those services looks like this:

```C#
using Lens.Core.App.Console;
using Microsoft.Extensions.DependencyInjection;

namespace lens.sample.console;

public class Program : ProgramBase
{
  public Program()
  {
    ApplicationSetup = (hostBuilderContext, applicationSetupBuilder) =>
    {
      applicationSetupBuilder.Services
        .AddHostedService<BackgroundService>()
        .Add<IEmailService, EmailService();
    };
  }

  static Task Main(params string[] args) => Start(args);
}
```

Of course, when that ApplicationSetup method is becoming too big, the inline method shown here not so nice. A better way would be to create a method and pass that in. That could look like this:

```C#
using Lens.Core.App.Console;
using Lens.Core.Lib.Builders;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;

namespace lens.sample.console;

public class Program : ProgramBase
{
  public Program()
  {
    ApplicationSetup = OnApplicationSetup;
  }

  static Task Main(params string[] args) => Start(args);

  public static void OnApplicationSetup(HostBuilderContext hostBuilderContext, IApplicationSetupBuilder applicationSetupBuilder)
  {
    applicationSetupBuilder.Services
        .AddHostedService<BackgroundService>()
        .Add<IEmailService, EmailService();
  }
}
```

# Starting a Web Application

Starting a web application is as simple as deriving your program from `Lens.Core.App.Web.ProgramBase<TStartup>`. This looks like this:

```C#
using Lens.Core.App.Web;

namespace lens.sample.web;

public class Program : ProgramBase<Startup>
{
    static Task Main(params string[] args) => Start(args);
}

public class Startup : StartupBase
{
    public Startup(IConfiguration configuration) : base(configuration) { }

    public override void OnSetupApplication(IApplicationSetupBuilder applicationSetup)
    {
        base.OnSetupApplication(applicationSetup);

        // Add business logic using services
        applicationSetup
            .Services
                .AddHostedService<GraphSubscriber>();
    }
}
```

The main diffence to a console application is that web applications make use of a `Startup`-class where the application is configured. It serves the same goal as the `ApplicationSetup`-method we used when starting a console app.

Now, when it comes to a web application, there is a bit more to it then when creating a console application. For starters, there is way more to configure. This is inherent to ASP.net core and, in short, this is why:

In a web application, when a request is received by a web-server (kestrel in our case), this request is handed off to a series of methods (middleware) that each can look a the request and run some logic accordingly. Each of these middlewares usually can be configured to influence how they behave. That is why we start by adding services to our dependency injection container. Those services are often required and used by the middleware to run their logic. After we added those services we actually add middleware to the pipeline.

All the basic services and middleware are all taken care of by the `StartupBase`. But, as might be expected, in your `Startup` you can do some configuration on the existing logic and also add your own logic there (and you should, since you want to implement some business logic).

## Use settings to configure a web application

## Extend a web application
