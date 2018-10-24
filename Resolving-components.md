### Foreword

Most of the time you won't need to actually call `container->resolve< T >()` by yourself since the container will do it for you automatically.

### Resolve by type

```cpp
auto object = container->resolve< T >();
```

`object` is a `std::shared_ptr< T >`.

### Resolve by both type and name

```cpp
auto lObject = container->resolveNamed< T >("lObject");
```

`object` is a `std::shared_ptr< T >`.

### Resolve all components of a kind

```cpp
auto objects = container->resolveAll< T >();
```

`objects` is a `std::vector< std::shared_ptr< T > >`.

### Configuring the resolution behavior

Read [this section](https://github.com/ybainier/Hypodermic/wiki/Resolution-behavior-configuration) to learn more about the runtime registration behavior.