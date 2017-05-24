From day one, Hypodermic has been using `std::shared_ptr` when some other librairies allow to inject `std::unique_ptr`, references, etc. It may look like a limitation but we do think it is something good.

What if we know that the instance of a component should be non-shared accross other components, that is, created everytime the container is asked to resolve it? It is true that sometimes we would like to write things like this:

```cpp
class Bus
{
public:
    Bus(std::unique_ptr< IDispatcher >&& dispatcher)
        : m_dispatcher(std::move(dispatcher))
    {}

private:
    std::unique_ptr< IDispatcher > m_dispatcher;
};
```

We configured the container kind of like this:

```cpp
builder.registerType< Bus >().singleInstance();
builder.registerType< Dispatcher >().as< IDispatcher >();
```

The _registration_ of `Dispatcher` is not configured to be a _single instance_.
So that's it? Why not letting the container infer that `Dispatcher` needs to be passed a unique pointer and even safely checks the configuration we provided?

Well, as the application is growing more and more, we would like the dispatcher to expose some metrics so we can publish them periodically from another component, for instance.

So we add an interface and reconfigure the container like so:

```cpp
builder.registerType< Bus >().singleInstance();

builder.registerType< Dispatcher >()
       .as< IDispatcher >()
       .as< IInboundMessageCountProvider >();

builder.registerType< InboundMessageCountPublisher >();
```

and

```cpp
class InboundMessageCountPublisher
{
public:
    InboundMessageCountPublisher(std::unique_ptr< IInboundMessageCountProvider >&& messageCountProvider)
        : m_messageCountProvider(std::move(messageCountProvider))
    {}

private:
    std::unique_ptr< IInboundMessageCountProvider > m_messageCountProvider;
};
```

Wait? What is the container supposed to do here? Inject another instance of `Dispatcher`? Yes, it would definitely do that but that would break the intent here because `IInboundMessageCountProvider` and `IDispatcher` _don't share the same state_.