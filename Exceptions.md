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
See [unit tests](https://github.com/SapphireSuite/Logger/blob/main/Tests/UnitTests/Exceptions/Exception_DefaultTests.cpp) for more examples.



# Equals
The **Equals** exception is used to ensure **equality** (throw on failure aka NOT equals).\
**LHS** and **RHS** arguments must be provided. Their names and values will automatically be logged as a string.
```cpp
SA_ASSERT((Equals, myInt1, myInt2), MyChannel, "My details");
```
```
[17:4:4] {AssertFailure - MyChannel}    main.cpp:38 - int main()
Msg:    'myInt1' == 'myInt2' => { 1 == 2 }: Values must be equal.
Dets:   My details
```
For **float** and **double** parameters, a '_NearlyEquals_' is performed using [`std::numeric_limits<T>::epsilon()`](https://en.cppreference.com/w/cpp/types/numeric_limits/epsilon).

See [unit tests](https://github.com/SapphireSuite/Logger/blob/main/Tests/UnitTests/Exceptions/Exception_EqualsTests.cpp) for more examples.

## Equals0
Specialization for friendly **equals 0** checks.
```cpp
SA_ASSERT((Equals0, myInt1), MyChannel, "My details");
```
```
[17:8:41] {AssertFailure - MyChannel}   main.cpp:43 - int main()
Msg:    myInt1 == i() => { 1 == 0 }: Values must be equal.
Dets:   My details
```
See [unit tests](https://github.com/SapphireSuite/Logger/blob/main/Tests/UnitTests/Exceptions/Exception_Equals0Tests.cpp) for more examples.

## Equals1
Specialization for friendly **equals 1** checks.
```cpp
SA_ASSERT((Equals1, myInt1), MyChannel, "My details");
```
```
[17:9:36] {AssertSuccess - MyChannel}   main.cpp:43 - int main()
Msg:    myInt1 == i(1) => { 1 == 1 }: Values must be equal.
Dets:   My details
```
See [unit tests](https://github.com/SapphireSuite/Logger/blob/main/Tests/UnitTests/Exceptions/Exception_Equals1Tests.cpp) for more examples.


# NotEquals
The **NotEquals** exception is used to ensure **non-equality** (throw on failure aka EQUALS).\
**LHS** and **RHS** arguments must be provided. Their names and values will automatically be logged as a string.
```cpp
SA_ASSERT((NotEquals, myInt1, myInt2), MyChannel, "My details");
```
```
[17:4:4] {AssertSuccess - MyChannel}    main.cpp:38 - int main()
Msg:    'myInt1' != 'myInt2' => { 1 != 2 }: Values must be NOT equal.
Dets:   My details
```
For **float** and **double** parameters, a '_NearlyEquals_' is performed using [`std::numeric_limits<T>::epsilon()`](https://en.cppreference.com/w/cpp/types/numeric_limits/epsilon).

See [unit tests](https://github.com/SapphireSuite/Logger/blob/main/Tests/UnitTests/Exceptions/Exception_NotEqualsTests.cpp) for more examples.

## NotEquals0
Specialization for friendly **not equals 0** checks.
```cpp
SA_ASSERT((NotEquals0, myInt1), MyChannel, "My details");
```
```
[17:8:41] {AssertSuccess - MyChannel}   main.cpp:43 - int main()
Msg:    myInt1 != i() => { 1 != 0 }: Values must be NOT equal.
Dets:   My details
```
See [unit tests](https://github.com/SapphireSuite/Logger/blob/main/Tests/UnitTests/Exceptions/Exception_NotEquals0Tests.cpp) for more examples.

## NotEquals1
Specialization for friendly **not equals 1** checks.
```cpp
SA_ASSERT((NotEquals1, myInt1), MyChannel, "My details");
```
```
[17:9:36] {AssertFailure - MyChannel}   main.cpp:43 - int main()
Msg:    myInt1 != i(1) => { 1 != 1 }: Values must be NOT equal.
Dets:   My details
```
See [unit tests](https://github.com/SapphireSuite/Logger/blob/main/Tests/UnitTests/Exceptions/Exception_NotEquals1Tests.cpp) for more examples.


# Nullptr
The **Nullptr** exception is used to check the **NON-nullity** of a pointer. Throw on **null** pointer provided.
```cpp
SA_ASSERT((Nullptr, myPtr), MyChannel, "My details");
```
```
[17:18:5] {AssertFailure - MyChannel}   main.cpp:48 - int main()
Msg:    myPtr must be not null!
Dets:   My details
```
See [unit tests](https://github.com/SapphireSuite/Logger/blob/main/Tests/UnitTests/Exceptions/Exception_NullptrTests.cpp) for more examples.



# OutOfRange
The **OutOfRange** exception is used to check index access range.\
`currIndex` (index to access), `minBound`, and `maxBound` arguments must be provided. Their names and values will automatically be logged.
```cpp
SA_ASSERT((OutOfRange, myIndex, minBound, maxBound), MyChannel, "My details");
```
```
[17:22:25] {AssertFailure - MyChannel}  main.cpp:53 - int main()
Msg:    Index 'myIndex' [9] is out of range ['minBound';'maxBound'] => [1;7]
Dets:   My details
```
See [unit tests](https://github.com/SapphireSuite/Logger/blob/main/Tests/UnitTests/Exceptions/Exception_OutOfRangeTests.cpp) for more examples.



# OutOfArrayRange
The **OutOfArrayRange** exception is used to check index access range within an array.\
Any array type can be provided, however the `size()` method must be implemented.\
`currIndex` (index to access) and `array` must be provided. Additional `minBound` and `maxBound` within the array size can be provided. All their names and values will automatically be logged.
```cpp
int myIndex = 1;
std::vector<int> myVector = {1, 5, 3, 8, 6, 2};
SA_ASSERT((OutOfArrayRange, myIndex, myVector), MyChannel, "My details");
SA_ASSERT((OutOfArrayRange, myIndex, myVector, 2, 4), MyChannel, "My details");
```
```
[17:27:25] {AssertSuccess - MyChannel}  main.cpp:58 - int main()
Msg:    Index 'myIndex' [1] must be in array 'myVector' range [0;5]
Dets:   My details

[17:27:25] {AssertFailure - MyChannel}  main.cpp:59 - int main()
Msg:    Index 'myIndex' [1] must be in array 'myVector' range [2;4]
Dets:   My details

terminate called after throwing an instance of 'SA::Exception_OutOfArrayRange'
```
See [unit tests](https://github.com/SapphireSuite/Logger/blob/main/Tests/UnitTests/Exceptions/Exception_OutOfArrayRangeTests.cpp) for more examples.