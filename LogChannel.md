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