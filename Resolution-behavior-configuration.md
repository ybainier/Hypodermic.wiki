By default, Hypodermic lets you resolve *unknown components* as long as they can be registered and instantiated on-the-fly.

It applies on:
* default constructible objects
* objects with default constructible dependencies
* objects with registered dependencies

The runtime / on-the-fly registration mechanism can be turned off by invoking `Behavior::configureRuntimeRegistration(false)`. In this case, trying to resolve an unknown component *will throw an exception*.

**N.B.**: the container will use `Behavior::isRuntimeRegistrationEnabled()` to know the value of this setting, which defaults to `true`.