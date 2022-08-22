# The application startup process

## Introduction

Every application has a startup-phase where the behavior of an app in configured. Order in which this takes place matters and also sometimes gets confusing. Like do you first load your configuration, or do you first setup logging. If something goes wrong with loading configuration, you want to log that information, but if the way your logging is supposed to work comes from the configuration you're in a loop. That's why it is nice to have a base-library take care of all those details for you.

What every application does is the following:
- Create a host-builder (a dotnet core concept wrapping the application)
- Setup the dependency framework
- Setup logging
- Load configuration
- Register services into the DI (services holding your business logic)
- Run some initialization tasks (like creating and seeding an database or making sure a certain folder structure is available at a configured path).
- Run the rest of the application.