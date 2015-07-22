The DataManager manages data channel initialization and modules trying to
access them.

Modules can get the current data manager instance via `datamanager()`. It
returns a pointer to `lms::DataManager`.

## Accessing data channels
For accessing data channels the following methods are available:

```c++
template<typename T>
const T* readChannel(Module* module, const std::string &name);

template<typename T>
T* writeChannel(Module* module, const std::string &name);

template<typename T>
T* exclusiveWriteChannel(Module* module, const std::string &name);
```

All access methods return a pointer to the type that was given via the template
parameter `T`. The `readChannel` method returns a pointer to a const object,
therefore only const methods can be invoked on the data channel object and
member attributes are in read-only mode. Exclusive write is similar to write
but then no other writers or exclusive writers are allowed. All methods
initialize the data channel with the default constructor if it is not yet
initialized. All methods should be called in `initialize()` but they can be
used in `cycle()` as well but the cycle execution order can change in this
case.

## Channel mapping

Channel mapping allows for better reusing of existing modules. Instead of
changing the module's source code and recompiling it, channels can be renamed
to another channel in the config files. This can be done with
`<channelMapping>` inside the `<module>` tag:

```c++
<module>
  <name>image_loader</name>
  <channelMapping from="IMAGE" to="GREY_IMAGE" />
</module>
```

If the module requests the data channel `IMAGE` it will get `GREY_IMAGE`
instead. This mapping is transparent. That means the module's source can stay
as-is and the module cannot find out if a request was redirected.

## Serialize data channels
Serialization of data channels requires two steps:

1. Get permissions to data channels you want to serialize without initializing
them.
2. Serialize or deserialize them to byte streams.

Getting permissions to data channels is done with one the following methods:

```c++
void getReadAccess(Module* module, const std::string &name);

void getWriteAccess(Module* module, const std::string &name);

void getExclusiveWriteAccess(Module* module, const std::string &name);
```

All those methods are similar to the `read/writeChannel` methods but they do
not initialize the data channels and they do not return a pointer to the data
channel object.

The serialization itself is done with another pair of methods:

```c++
bool serializeChannel(Module* module, const std::string &name,
  std::ostream &os);

bool deserializeChannel(Module* module, const std::string &name,
  std::istream &is);
```

For `serializeChannel()` the module needs read or write access to the data
channel it wants to serialize. The `deserializeChannel()` method requires write
access. The data channel will be serialized into or deserialized from the given
stream. Only data channels implementing the `lms::Serializable` interface can
be serialized.
