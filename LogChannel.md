A LogChannel is a **string** composed of **sub-channels** with **separators** (`./_-\|`).\
When specifying a channel with the log macro, **no** `"` are required.\
Example:
```cpp
SA_LOG("Hello", Normal, MyGlobalChannel.MySubChannel);
```
```
[19:2:10][0] {Normal - MyGlobalChannel/MySubChannel}    main.cpp:53 - int main()
Msg:    Hello
```
In order for a LogChannel to be **enabled**, all sub-channels parents must be **enabled**.\
Example:
```cpp
// Output only if "SA", "SA.Render", "SA.Render.Vulkan", and "SA.Render.Vulkan.Texture" are enabled.
SA_LOG("Texture Created.", Info, SA.Render.Vulkan.Texture);

// Disable all sub-channels children of "SA.Render".
SA::Debug::logger->DisableLogChannel(L"SA.Render");
```

# Enabling/Disabling LogChannel
## Global
The functions `EnableLogChannel` and `DisableLogChannel` are accessible from the **Logger class** to enable/disable a log channel in all registered streams.\
Example:
```cpp
// Disable 'MyAPI/MyChannel1' LogChannel for all streams.
SA::Debug::logger->DisableLogChannel(L"MyAPI/MyChannel1");

// Enable 'MyAPI/MyChannel2' LogChannel for all streams.
SA::Debug::logger->EnableLogChannel(L"MyAPI/MyChannel1");
```
## Per-Stream
A `channelFilter` is accessible in each [`LogStream`](https://github.com/SapphireSuite/Logger/wiki/LogStreams) to control whether or not a log with this channel should be output.\
Example:
```cpp
// Create and register LogStream.
SA::ConsoleLogStream& cslStream  = SA::Debug::logger->CreateLogStream<SA::ConsoleLogStream>();

// Disable 'MyAPI/MyChannel1' LogChannel for this stream.
cslStream.channelFiler.SetChannelEnabled(L"MyAPI/MyChannel1", false);

// Enable 'MyAPI/MyChannel2' LogChannel for this stream.
cslStream.channelFiler.SetChannelEnabled(L"MyAPI/MyChannel2", true);
```