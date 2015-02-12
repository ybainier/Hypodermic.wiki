### Requirements

Hypodermic uses some Boost headers in their 1.47 version. It might work with older versions but it has not been tested. Additionally, you will need _Boost Test library_ in order to build and run the tests suite.
Get your free copy of Boost here http://www.boost.org/ or here http://www.boostpro.com/download/.

You must use a compiler that understands C++11 mainly used features:
  * `auto` keyword
  * `nullptr_t` type
  * lambda expressions
  * type_traits
  * std::shared_ptr

### Building Hypodermic

#### Windows

The easiest way to build Hypodermic and its tests suite is to open `Hypodermic.sln` with *Visual Studio >= 2010*.

#### Linux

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

#### Installation
```
$ pwd
/home/yohan/hypodermic/build

$ sudo make install
```
Header files will be located under `<prefix>/include/Hypodermic/`, the library itself will be under `<prefix>/lib/`.

#### Uninstallation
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
