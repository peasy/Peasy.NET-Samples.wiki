The Orders.com solution contains projects for the middle tier, tests for the middle tier, UI, and HTTP Services.  The projects within this solution are the suggested layout for applications that consume a middle tier written with the peasy framework. 

#### [Orders.com.BLL.Tests](https://github.com/peasy/Samples/tree/master/Orders.com.BLL.Tests)
Contains unit tests for classes in Orders.com.BLL.

#### [Orders.com.BLL](https://github.com/peasy/Samples/tree/master/Orders.com.BLL)
Represents the middle-tier written with peasy and can be consumed by any .NET client.  Contains business services, commands, and rules.  This project contains a nuget reference to [peasy](https://github.com/peasy/Peasy.NET).

#### [Orders.com.DAL.EF](https://github.com/peasy/Samples/tree/master/Orders.com.DAL.EF)
Represents [data proxy](https://github.com/peasy/Peasy.NET/wiki/Data-Proxy) implementations that when consumed by the business services, interacts with Entity Framework 6.0 to communicate with a SQL Server database.  This project contains a nuget reference to [Peasy.DAL.EF6](https://github.com/peasy/Peasy.DataProxy.EF6).

#### [Orders.com.DAL.Http](https://github.com/peasy/Samples/tree/master/Orders.com.DAL.Http)
Represents [data proxy](https://github.com/peasy/Peasy.NET/wiki/Data-Proxy) implementations that when consumed by the business services, issue HTTP invocations to communicate with the [Web Api application](https://github.com/peasy/Samples/wiki/Solution-and-project-structure#orderscomwebapi).  This project contains a nuget reference to [Peasy.DAL.Http](https://github.com/peasy/Peasy.DataProxy.Http).

#### [Orders.com.DAL.InMemory](https://github.com/peasy/Samples/tree/master/Orders.com.DAL.InMemory)
Represents [data proxy](https://github.com/peasy/Peasy.NET/wiki/Data-Proxy) implementations that when consumed by the business services, interacts with in-memory data stores.
This project contains a nuget reference to [Peasy.DAL.InMemory](https://github.com/peasy/Peasy.DataProxy.InMemory).

#### [Orders.com.WPF](https://github.com/peasy/Samples/tree/master/Orders.com.WPF)
Represents the windows client version of the Orders.com application.  This application consumes the [Orders.com.BLL](https://github.com/peasy/Samples/wiki/Solution-and-project-structure#orderscombll) project and supports [multiple data proxy configurations](https://github.com/peasy/Samples#configurations).

#### [Orders.com.Web.Api](https://github.com/peasy/Samples/tree/master/Orders.com.Web.Api)
Represents the HTTP client version of the Orders.com application.  This application consumes the [Orders.com.BLL](https://github.com/peasy/Samples/wiki/Solution-and-project-structure#orderscombll) project and supports [multiple data proxy configurations](https://github.com/peasy/Samples#configurations).  This application can be consumed by .NET and non-.NET clients via the HTTP protocol.

#### [Orders.com.Web.MVC](https://github.com/peasy/Samples/tree/master/Orders.com.Web.MVC)
Represents the web client version of the Orders.com application.  This application consumes the [Orders.com.BLL](https://github.com/peasy/Samples/wiki/Solution-and-project-structure#orderscombll) project and supports [multiple data proxy configurations](https://github.com/peasy/Samples#configurations).
