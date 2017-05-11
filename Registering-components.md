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

builder.registerType< MessageDispatcher >()
       .named< IMessageDispatcher >("LeDispatcher");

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

## Hooking activation

You can provide a hook when instances are _activated_ by the container. [Read the doc here](https://github.com/ybainier/Hypodermic/wiki/Activation-hooks).

## Controlling lifetime

You can configure Hypodermic to expand or narrow the lifetime of your registrations. Read [this section](https://github.com/ybainier/Hypodermic/wiki/Controlling-lifetime) of the wiki to know how to do it.

## Providing fallbacks

Read [this section](https://github.com/ybainier/Hypodermic/wiki/Fallback-registrations) to learn how you can free yourself from registering default components in a particular order.