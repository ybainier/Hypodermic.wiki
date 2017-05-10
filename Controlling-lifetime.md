## Shared instances

When you register an instance, it is automatically supposed to be a _single instance_ that will be shared accross the application through its entire lifespan.

```cpp
ContainerBuilder builder;

auto configuration = std::make_shared< DispatcherConfiguration >();
builder.registerInstance(configuration);

auto container = builder.build();

auto resolvedConfiguration = container->resolve< DispatcherConfiguration >();
assert(resolvedConfiguration == configuration);
```

You can explicitly tell the container that an object should be created only once by using `singleInstance`.

```cpp
ContainerBuilder builder;

builder.registerType< MessageDispatcher >().as< IMessageDispatcher >().singleInstance();

auto container = builder.build();

auto dispatcher1 = container->resolve< IMessageDispatcher >();
auto dispatcher2 = container->resolve< IMessageDispatcher >();
assert(dispatcher1 == dispatcher2);
```

## Nested containers

blah blah blah