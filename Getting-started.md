Say we have an application that needs to serialize and write some messages.

```cpp
// We can provide an abstraction for the serializer since we only
// need to know that we want to serialize a message in a stream.
class IMessageSerializer
{
public:
    virtual ~IMessageSerializer() = default;

    virtual void serialize(const std::string& message, std::ostream& stream) = 0;
};

// We implement a basic serializer which will write the length of
// the message before writing the message itself.
class LengthPrefixedMessageSerializer : public IMessageSerializer
{
public:
    void serialize(const std::string& message, std::ostream& stream) override
    {
        stream << message.size();
        stream << message;
    }
};

// The abstraction on the writer tells us that we can pass this
// object a message and it will do the job of writing it somewhere.
class IMessageWriter
{
public:
    virtual ~IMessageWriter() = default;

    virtual void write(const std::string& message) = 0;
};

// Eventually, we implement a writer that will be responsible for serializing
// the messages in the console. You can see it is injected a serializer.
class ConsoleMessageWriter : public IMessageWriter
{
public:
    explicit ConsoleMessageWriter(const std::shared_ptr< IMessageSerializer >& serializer)
        : m_serializer(serializer)
    {
    }

    void write(const std::string& message) override
    {
        m_serializer->serialize(message, std::cout);
    }

private:
    std::shared_ptr< IMessageSerializer > m_serializer;
};
```