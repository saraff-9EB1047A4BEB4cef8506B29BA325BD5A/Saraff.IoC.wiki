# Injection Patterns
## Constructor Injection
```c#

internal sealed class MyCustomClass {

    [IoC.ServiceRequired]
    public MyCustomClass(IService1 svc1) {
    }

    // ...
}
```

```c#
internal sealed class Service2:Component, IService2 {

    [IoC.ServiceRequired]
    public Service2(IService1 svc1) {
    }

    // ...
}
```
## Property Setter Injection
```c#
    internal sealed class MyCustomClass {

        // ...

        [IoC.ServiceRequired]
        public IService1 Svc1 {
            get;
            set;
        }

        // ...

    }
```

```c#
internal sealed class Service2:Component, IService2 {

    // ...

    [IoC.ServiceRequired]
    public IService1 Svc1 {
        get;
        set;
    }

    // ...
}
```
## IServiceProvider
```c#
internal sealed class Service2:Component, IService2 {

    // ...

    private IService1 Svc2 {
        get {
            return this.GetService(typeof(IService1)) as IService1;
        }
    }

    // ...

}
```

```c#
using(var _container = new IoC.ServiceContainer()) {

    //...

    var _provider = _container as IServiceProvider;
    var _svc = _provider.GetService(typeof(IService1)) as IService1;

    //...
}
```
