#### [Orders.com.BLL.Tests](https://github.com/peasy/Samples/tree/master/Orders.com.BLL.Tests)
Contains unit tests for classes in Orders.com.BLL

#### [Orders.com.BLL](https://github.com/peasy/Samples/tree/master/Orders.com.BLL)
Represents the middle-tier written with peasy.  Contains business services, commands, and rules.

#### [Orders.com.DAL.EF](https://github.com/peasy/Samples/tree/master/Orders.com.DAL.EF)
Represents [data proxy]() implementations that when consumed by the business services, interacts with Entity Framework 6.0 to communicate with a SQL Server database.  This project contains a nuget reference to [Peasy.DAL.EF6]().

#### [Orders.com.DAL.Http](https://github.com/peasy/Samples/tree/master/Orders.com.DAL.Http)
Represents [data proxy]() implementations that when consumed by the business services, issue HTTP invocations to communicate with the [Web Api application]().  This project contains a nuget reference to [Peasy.DAL.Http]().

#### [Orders.com.DAL.InMemory](https://github.com/peasy/Samples/tree/master/Orders.com.DAL.InMemory)
Represents [data proxy]() implementations that when consumed by the business services, interacts with in-memory data stores.
This project contains a nuget reference to [Peasy.DAL.InMemory]().

#### [Orders.com.WPF](https://github.com/peasy/Samples/tree/master/Orders.com.WPF)
Represents the windows client of the Orders.com application.  This application consumes the [Orders.com.BLL]() project and supports [multiple data proxy configurations]().

#### [Orders.com.Web.Api](https://github.com/peasy/Samples/tree/master/Orders.com.Web.Api)
Represents the HTTP client of the Orders.com application.  This application consumes the [Orders.com.BLL]() project and supports [multiple data proxy configurations]().

#### [Orders.com.Web.MVC](https://github.com/peasy/Samples/tree/master/Orders.com.Web.MVC)
Represents the web client of the Orders.com application.  This application consumes the [Orders.com.BLL]() project and supports [multiple data proxy configurations]().
