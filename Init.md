By default, logging using [_Macros_](https://github.com/SapphireSuite/Logger/wiki/Macros) will automatically output in the console (simple logging, no colors).\
**No initialization** is required. However, for custom implementation and advanced logging, multiple initialization are possible.

### CMake
Add the subdirectory to the build tree and link the library to your taget:
```cmake
add_subdirectory(Logger)
target_link_libraries(<target> <link> SA_Logger)
```

# Callback Init

Logger callback is init by default with simple console output.\
For **simple** custom logging, set the callback to your custom implementation:
```cpp
void MyCustomLogCallback(SA::Log _log);

SA::Debug::logCB = MyCustomLogCallback;
```

# Logger Fast Init
For **advanced** logging with fast init, simply use:
```cpp
SA::Debug::InitDefaultLogger(); // Single-thread (thread-unsafe) logger.

// OR

SA::Debug::InitDefaultLoggerThread(); // Multi-thread (safe) logger.
```
This will enable by default **console color** and **file** logging.

# Logger Full Init
Create the Logger variable and register it to the static instance:
```cpp
SA::Logger myLogger; // Single-thread (thread-unsafe) logger.

// OR

SA::LoggerThread myLogger; /// Multi-thread (safe) logger.

// Register logger to static instance.
Sa::Debug::logger = &myLogger;
```
Add [_LogStreams_](https://github.com/SapphireSuite/Logger/wiki/LogStreams) output to the logger:
```cpp
// Output to console with colors.
SA::ConsoleLogStream& cslStream = myLogger.CreateSteam<SA::ConsoleLogStream>();

// Output to file (default Log/Log.txt).
SA::FileLogStream& fileStream = myLogger.CreateSteam<SA::FileLogStream>("Log/my_log.txt");
```