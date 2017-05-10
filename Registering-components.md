## Basic registrations

### Register a type

```cpp
ContainerBuilder builder;

builder.registerType< MessageDispatcher >();
```

### Register an instance

```cpp
ContainerBuilder builder;

auto configuration = std::make_shared< DispatcherConfiguration >();
builder.registerInstance(configuration);
```

### Register a factory

```cpp
ContainerBuilder builder;

builder.registerInstanceFactory([](ComponentContext&)
{
    return std::make_shared< ThreadPool >(std::thread::hardware_concurrency());
});
```

## Registrations as abstractions

When registering _types_, _instances_, or _instance factories_, you may want the container to know them by their abstraction(s).

### Using As

```cpp
ContainerBuilder builder;

builder.registerType< MessageDispatcher >().as< IMessageDispatcher >();
```

The container will give an instance of `MessageDispatcher` when it is asked to resolve a `IMessageDispatcher`.

**Note**: it will no longer be able to resolve `MessageDispatcher` when you use `as`.

### Using Named

#### On an abstraction

```cpp
ContainerBuilder builder;

builder.registerType< MessageDispatcher >().named< IMessageDispatcher >("LeDispatcher");

auto leDispatcher = container->resolveNamed< IMessageDispatcher >("LeDispatcher");
```

The container looks up for an implementation of `IMessageDispatcher` named "LeDispatcher".

**Note**: it won't be able to resolve `IMessageDispatcher` if you don't provide the name you gave at the same time.

#### On the registered type itself

```cpp
ContainerBuilder builder;

builder.registerType< MessageDispatcher >().named("LeDispatcher");

auto leDispatcher = container->resolveNamed< MessageDispatcher >("LeDispatcher");
```

Using `named` without passing a type does two things: letting the container know about the `MessageDispatcher` implementation named "LeDispatcher" and registering the type as itself. It is basically like calling `asSelf`.

### Using AsSelf

```cpp
ContainerBuilder builder;

builder.registerType< MessageDispatcher >().as< IMessageDispatcher >().asSelf();
```

This way, you explicitly tell the container that both `MessageDispatcher` and `IMessageDispatcher` can be resolvable.

## Controlling lifetime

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

## Providing a fallback

You should keep in mind that Hypodermic will resolve a type by using its last registration.

```cpp
ContainerBuilder builder;

builder.registerType< MessageDispatcher >().as< IMessageDispatcher >();
builder.registerType< NoopMessageDispatcher >().as< IMessageDispatcher >();

auto container = builder.build();

// This will return an instance of NoopMessageDispatcher... d'uh
auto dispatcher = container->resolve< IMessageDispatcher >();
```

As your application grows in size and complexity, some modules will register themselves in the container and might provide some default implementations. To be free from knowing in which order the modules should be registered, default/fallback registrations can be tagged via `useIfNone`.

```cpp
ContainerBuilder builder;

builder.registerType< MessageDispatcher >().as< IMessageDispatcher >();
builder.registerType< NoopMessageDispatcher >().as< IMessageDispatcher >().useIfNone();

auto container = builder.build();

// This will return an instance of MessageDispatcher
auto dispatcher = container->resolve< IMessageDispatcher >();
```