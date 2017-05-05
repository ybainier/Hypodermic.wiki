## Requirements

Hypodermic uses some Boost headers in their 1.47 version. It might work with older versions but it has not been tested. Additionally, you will need _Boost Test library_ in order to build and run the tests suite.
Get your free copy of Boost here http://www.boost.org/ or here http://www.boostpro.com/download/.

You must use a compiler that understands C++11 mainly used features:
  * `auto` keyword
  * `nullptr_t` type
  * lambda expressions
  * type_traits
  * std::shared_ptr

## Building Hypodermic

### Windows

The easiest way to build Hypodermic and its tests suite is to open `Hypodermic.sln` with *Visual Studio >= 2010*.

### Linux

You need [CMake](http://www.cmake.org/) in order to build Hypodermic.

```
$ pwd
/home/yohan/hypodermic

$ mkdir build
$ cd build
$ cmake ..
$ make
```

**N.B.**: Tested with gcc 4.5.3.

### Installation
```
$ pwd
/home/yohan/hypodermic/build

$ sudo make install
```
Header files will be located under `<prefix>/include/Hypodermic/`, the library itself will be under `<prefix>/lib/`.

### Uninstallation
```
$ pwd
/home/yohan/hypodermic
```

If you have not run `cmake` yet, you will have to do so:
```
$ mkdir build
$ cd build
$ cmake ..
```

Eventually, you can uninstall Hypodermic:
```
$ pwd
/home/yohan/hypodermic/build

$ sudo make uninstall
```

## Getting your container ready

Components are _registered_ in a `ContainerBuilder`.
```cpp
ContainerBuilder builder;
```

Consider these classes:

![Sample class hierarchy](https://raw.githubusercontent.com/ybainier/Hypodermic/master/resources/home_page_simple_diagram.png "Sample class hierarchy")


### Basics

#### Registering an instance
```cpp
auto driver = std::make_shared< Driver >();
builder.registerInstance(driver);
```
This instance will be _shared_ across any other components that will need to _resolve_ a `Driver`.

**N.B.**: once you registered an instance, you are no longer responsible for its destruction since it will be _shared_ in your application --that is, managed by your IoC container--. Deleting a registered instance will likely cause flaws in your application (an immediate segfault if you're lucky).

#### Registering a type
```cpp
builder.registerType< Driver >();
```
This is narrowly equivalent to the expression `builder.registerType< Driver >(CREATE(new Driver));`.

#### Registering a lambda expression type builder
```cpp
builder.registerType< Driver >(
    [](IComponentContext&) -> Driver*
    {
        return new Driver;
    }));
```
this can be folded by using the Hypodermic macro `CREATE` defined in `Helpers.h`:
```cpp
builder.registerType< Driver >(CREATE(new Driver));
```
**Note:** to avoid any conflicts, Hypodermic's macros can be disabled by defining `HYPODERMIC_NO_HELPERS`.

### Intermediate

#### Registering a concrete type as interfaces
The `as()` method can be used and chain to allow _polymorphic resolution_.
```cpp
builder.registerType< Driver >()->as< IDriver >()->as< IRobot >();
```

#### Expressing dependencies
Using a lambda expression to chain dependencies resolution:
```cpp
builder.registerType< Car >(
    [](IComponentContext& c) -> Car*
    {
        return new Car(c.resolve< IDriver >());
    }));
```
or a helper to make it fit in a single line:
```cpp
builder.registerType< Car >(CREATE(new Car(INJECT(IDriver))));
```

#### Type autowiring
Hypodermic offers API developers the ability to _describe_ their types' constructors.
```cpp
class Car : public ICar
{
public:
    typedef AutowiredConstructor< Car(IDriver*) > AutowiredSignature;

    Car(std::shared_ptr< IDriver > driver);
}
```
The type `Car::AutowiredSignature` will be used when you register `Car` like so:
```cpp
builder.autowireType< Car >()->as< ICar >();
builder.registerType< Driver >()-as< IDriver >();

...

auto car = container->resolve< ICar >();
```
It actually is a little bit intrusive but this spares you the cost of writing every single dependency of the type you are registering.

#### Tweaking sharing mode
By default, Hypodermic will not share registered types --i.e. lifetime is _transient_--. To prevent Hypodermic from creating a new instance from a peculiar type each time it gets resolved you have to invoke `singleInstance()`:
```cpp
builder.registerType< Driver >()->as< IDriver >()->singleInstance();
```
or
```cpp
builder.registerType< Car >(CREATE(new Car(INJECT(IDriver))))->as< ICar >()->singleInstance();
```
That means every time Hypodermic will need `IDriver` or `ICar`, it will create them only once and use a cached value for the next calls to resolve.