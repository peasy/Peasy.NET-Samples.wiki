#### WPF &#8594; SQL Server
![WPF &#8594; SQL Server](https://www.dropbox.com/s/02stvqm7dby969m/WPF-SQL%20%282%29.png?dl=0&raw=1)

Watch the configuration video [here](https://youtu.be/LR1IuSnf9yc).

In this scenario, the WPF client consumes [business services](https://github.com/peasy/Peasy.NET/wiki/ServiceBase) that are injected with [data proxies](https://github.com/peasy/Peasy.NET/wiki/Data-Proxy) that use Entity Framework 6.0 to communicate with a SQL Server database.  

To configure the WPF application to use business services injected with EF6 data proxies, locate the ```MainWindow_Loaded``` event handler in the [MainWindow](https://github.com/peasy/Samples/blob/master/Orders.com.WPF/MainWindow.xaml.cs) class and ensure the following line exists:

```c#
void MainWindow_Loaded(object sender, RoutedEventArgs e)
{
    ConfigureEFUsage();
}
```

The ```ConfigureEFUsage``` method instantiates the business services and passes concrete [EF6 data proxies](https://github.com/peasy/Peasy.DataProxy.EF6) to them for data access.

Before running the application, be sure to [setup SQL Server](https://github.com/peasy/Samples#sql-server-setup) after changing the configuration. 

To run the application, ensure that the WPF project is set as the startup project.