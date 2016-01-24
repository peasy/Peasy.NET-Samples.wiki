#### WPF &#8594; In Memory

![WPF &#8594; In Memory](https://www.dropbox.com/s/yls7db3j3pxy4ol/WPF%20%281%29.png?dl=0&raw=1)

Watch the configuration video [here](https://youtu.be/_3OqgR3Fk30).

In this scenario, the WPF client consumes [business services](https://github.com/peasy/Peasy.NET/wiki/ServiceBase) that are injected with [data proxies](https://github.com/peasy/Peasy.NET/wiki/Data-Proxy) that communicate with in-memory data stores.  

To configure the WPF application to use business services that are injected with in-memory data proxies, locate the ```MainWindow_Loaded``` event handler in the [MainWindow](https://github.com/peasy/Samples/blob/master/Orders.com.WPF/MainWindow.xaml.cs) class and ensure the following line exists:

```c#
void MainWindow_Loaded(object sender, RoutedEventArgs e)
{
    ConfigureInMemoryUsage();
}
```

The ```ConfigureInMemoryUsage``` method instantiates the business services and passes concrete [in-memory data proxies](https://github.com/peasy/Peasy.DataProxy.InMemory) to them for data access.

To run the application, ensure that the WPF project is set as the startup project.