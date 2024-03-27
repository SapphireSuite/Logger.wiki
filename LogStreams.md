**LogStreams** are classes that can be created and registered into the logger for **custom log output**.\
By default, a ALogStream has a `levelFlags` (see [LogLevel](https://github.com/SapphireSuite/Logger/wiki/LogLevel)) and a `channelFilter` (see [LogChannel](https://github.com/SapphireSuite/Logger/wiki/LogChannel)) to filter levels and channels.
```cpp
// Create and register LogStream.
SA::ConsoleLogStream& cslStream  = SA::Debug::logger->CreateLogStream<SA::ConsoleLogStream>();

// Remove warning level.
cslStream.levelFlags &= ~SA::LogLevel::Warning;

// Add AssertionSuccess level.
cslStream.levelFlags |= SA::LogLevel::AssertionSuccess;
```

## Custom implementation
**Extend** the log stream system by implementing your own stream class:
```cpp
class MyCustomLogStream : public ALogStream
{
public:
	int i = 0;
	float f = 0.0f;

	MyCustomLogStream(int _i, float _f);

	// Should implement.
	// Flushing stream.
	void Flush() override;

protected:
	// Must implement.
	// Custom output.
	void Output(const Log& _log) override;
};

// Create and register Stream.
MyCustomLogStream& myStream = SA::Debug::logger->CreateLogStream<MyCustomLogStream>(2, 12.45f);

// Edit stream parameters.
myStream.f = 5.2f;
```

See **ConsoleLogStream**[.hpp](https://github.com/SapphireSuite/Logger/blob/main/Include/SA/Logger/Streams/Console/ConsoleLogStream.hpp)/[.cpp](https://github.com/SapphireSuite/Logger/blob/main/Source/SA/Logger/Streams/Console/ConsoleLogStream.cpp) or **FileLogStream**[.hpp](https://github.com/SapphireSuite/Logger/blob/main/Include/SA/Logger/Streams/File/FileLogStream.hpp)/[.cpp](https://github.com/SapphireSuite/Logger/blob/main/Source/SA/Logger/Streams/File/FileLogStream.cpp) for exemple implementation.