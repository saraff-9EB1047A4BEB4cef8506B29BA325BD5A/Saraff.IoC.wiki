# Factory
```c#
using(var _container = new IoC.ServiceContainer()) {

    // ...

    var _obj2 = _container.CreateInstance(typeof(MyCustomClass));
    // or
    _obj2 = _container.CreateInstance<MyCustomClass>();

    // If the type is derived from a System.ComponentModel.Component
    // that instance will be placed into a container
    var _obj3 = _container.CreateInstance(typeof(MyCustomComponent));
    // or
    _obj3=_container.CreateInstance<MyCustomComponent>();

    // ...

}
```