# Lens framework

## Introduction

The lens-framework is an opinionated set of libraries that help you get started on production-worthy apps without writing too much boilerplate code. Yet, all the features and functionality you want in an app is present.

So, whether you build aan Web Api or a Console app, out of the box DI and logging are used, background-services can easily be started, web-apps are authenticated by default, swagger is available, etc. All the stuff you never start with, but eventually will always add to your project. So, why not start with a solutions that has it all in place and allows you to fine-tune or extend it to your needs? Really, as application-builders we want to focus on business solutions and value, and not the boilerplate code.

That being said, it is opinionated, meaning there is a set of libraries we use in the core solution that, if you were to start from scratch, you could have made different choices about. For example, we use [Lamar](https://jasperfx.github.io/lamar/) as the dependency injection framework, logging is implemented using [Serilog](https://serilog.net/)-libaries we always include [AutoMapper](https://automapper.org/)

In the following pages we will dive deeper into how you can use these libraries to get you started way faster.

## What we will cover

- [Libraries making up the core-framework](./core-framework-libraries)
- [Starting a new application](./getting-started/common-application-startup)
  - _[Describe the general startup process (setting up logging, setting up dependency injection, registering services, etc)]_
  - _{Describe the core packages used (MediatR, AutoMapper, Lamar IoC, Dapper, LinqKit, Serilog, ...)]_}
  - A new console application
    - _[Describe how starting a console-app works]_
  - A new web-api application
    - _[Describe how starting a web-app works]_
- Framework core services
  - _[Describe the core services available]_
- Framework solutions
  - Authentication / authorization
    - Anonymous
    - OAuth
    - AAD
    - API Key
  - Working with files
    - _[Describe how how to work with files/blobs]_
- Describe how background services work
- Working with data
  - _[Describe how AuditTrail works (both mssql and mysql implementations)]_