# List framework libraries

Below is the list of libraries that make up de framework.

Library | Description | Direct reference
---------|----------|---------
 _**Core libraries**_
 Core.Lib | Contains all things used in every application. This where most core references to opinionated packages are (so referencing this library includes all those packages as well) | Yes (if not already refencing another project holding a reference to this project. Big changes you are doing this already).
 Core.Lib.Web | If you're library is targeted towards being used in a web-application, you'll likely want to refence this library | Yes
 Core.Lib.Azure | If your library or application interacts with [Azure](https://azure.microsoft.com/), you'll likely want to reference this library | Yes
 _**App libraries**_
 Core.App | This library contains all the shared startup-logic of an app, regardless the kind of app. The main class in here is `ProgramBase.cs` where the actual boostrapping of an app is started | No (you'll reference the Core.App.Console or the Core.App.Web library)
 | Core.App.Console | When starting a console-app, this is the library to reference | Yes (if your project is an application, if you're building an library then NO)
 | Core.App.Web | When starting a web-app, this is the library to reference | Yes (if your project is an application, if you're building an library then NO)
 _**Data libraries**_
 | Core.Data | When you work with EntityFramework, this is where the shared logic lives | No (you'll probably want to choose whether to use SqlServer or MySql)
 | Core.Data.MySql | If you use EF to talk to a MySql database, reference this library | Yes
 | Core.Data.SqlServer | If you use EF to talk to a MS Sql Server (Azure SQL Server) database, reference this library | Yes
 _**Blob libraries**_
 | Core.Blob | A base library for working with blobs/files. Currently there are 2 implementations: `Azure blob-storage` and `filesystem` | No (you'll probably want to choose whether to use SqlServer or MySql as the metadata store for the blobs)
 | Core.Blob.Data.SqlServer | If you work with files and want the metadata-store to be saved to a SqlServer database | Yes
