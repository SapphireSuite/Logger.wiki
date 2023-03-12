# Default
The **Default** exception type only needs a **predicate** and will throw on failure.\
The predicate will automatically be logged as a string in the message.
```cpp
SA_ASSERT((Default, MyInit()), MyChannel, "MyAPI initialization failed");
```
```
[17:3:11] {AssertFailure - MyChannel}   main.cpp:37 - int main()
Msg:    MyInit()        evaluated to false!
Dets:   MyAPI initialization failed
```

# Equals
The **Equals** exception is used to ensure equality (throw on failure aka NOT equals).\
**LHS** and **RHS** arguments must be provided. Their names and values will automatically be logged as a string.
```cpp
SA_ASSERT((Equals, myInt1, myInt2), MyChannel, "My details");
```
```
[17:4:4] {AssertFailure - MyChannel}    main.cpp:38 - int main()
Msg:    'myInt1' == 'myInt2' => { 1 == 2 }: Values must be equal.
Dets:   My details
```