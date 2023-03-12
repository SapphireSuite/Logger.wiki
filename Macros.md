Helper C++ Macros are provided for user-friendly logging.\
\
See example [main.cpp](https://github.com/SapphireSuite/Logger/blob/main/Tests/Prototype/main.cpp) for more examples.

# SA_LOG
The _SA_LOG_ macro is used to log **anything** with an optional level, channel and details:
```cpp
SA_LOG(_str, _lvl = Normal, _channel = Default, _details = "");
```
Examples:
```cpp
SA_LOG("Hello");                                                 // Log with 'Normal' level in 'Default' channel.
SA_LOG(myInt);                                                   // Automatically convert to string using SA::ToString()
SA_LOG("Initialization success", Info);                          // 'Info' level in 'Default' channel.
SA_LOG("Initialization success", Info, MyAPIChannel);            // 'Info' level in 'MyAPIChannel' channel.
SA_LOG(("Hello with params: %1 %2", myInt, myStr), Info);	 // String with parameter formatting.
SA_LOG("Hello", Info, MyChannel, "My details");			 // Additional details.
SA_LOG("Hello", Info, MyChannel, ("My details %1", myInt));      // Use string formatting for details.
```
The **_str** and **_details** parameters can use [_StringFormatting_](https://github.com/SapphireSuite/Logger/wiki/StringFormatting)

# SA_WARN
The _SA_WARN_ macro is used to conditionally (on **false** predicate) log a **warning** in an optionnal channel with details.\
The predicate as a string is automatically logged:
```cpp
SA_WARN(_predicate, _channel = Default, _details = "");
```
Examples:
```cpp
SA_WARN(myValue == 1);                                          // Log "'myValue == 1' evaluated to false" if myValue != 1
                                                                // with 'Warning' level in 'Default' channel.

SA_WARN(myValue == 1, MyAPIChannel);                            // Optional 'MyAPIChannel' channel.
SA_WARN(myValue == 1, MyAPIChannel, "My details");              // Additional details (formatting possible).
SA_WARN(myValue == 1, MyAPIChannel, ("My details %1", myInt));  // Use string formatting for details.
```
The **_details** parameter can use [_StringFormatting_](https://github.com/SapphireSuite/Logger/wiki/StringFormatting)

# SA_ERROR
The _SA_ERROR_ macro is used to conditionally (on **false** predicate) log an **error** in an optional channel with details.\
The predicate as a string is automatically logged:
```cpp
SA_ERROR(_predicate, _channel = Default, _details = "");
```
Examples:
```cpp
SA_ERROR(myValue == 1);                                          // Log "'myValue == 1' evaluated to false" if myValue != 1
                                                                 // with 'Error' level in 'Default' channel.

SA_ERROR(myValue == 1, MyAPIChannel);                            // Optional 'MyAPIChannel' channel.
SA_ERROR(myValue == 1, MyAPIChannel, "My details");              // Additional details (formatting possible).
SA_ERROR(myValue == 1, MyAPIChannel, ("My details %1", myInt));  // Use string formatting for details.
```

# SA_ASSERT
the _SA_ASSERT_ macro is used to conditionally (on **false** exception's predicate) throw an **exception** in a channel with details. On predicate success (no throw), the exception is simply logged with the level 'AssertionSuccess'.
Arguments to build the exception must be provided:
```cpp
SA_ASSERT((_exceptionType, _params...), _channel = Default, _details = "");
```
Examples:
```cpp
SA_ASSERT((OutOfBound, 2, 0, 10), Default);	// Doesn't throw Exception_OutOfBound because 2 is in the range [0, 10].
SA_ASSERT((OutOfBound, 2, 5, 10), Default);	// Throw Exception_OutOfBound because 2 is not in the range [5, 10].
```

See [Exceptions](https://github.com/SapphireSuite/Logger/wiki/Exceptions) for the list of provided **exception types** and how to implement custom exception types.