# Why Mock?

Often when testing a program you will find that there are external dependencies that you do not have access to. This can be a pain for testing as it becomes hard to tell if a test is failing due to these dependencies, so to get around this we mock those dependencies. A mock is just a simulation of another object. 

## Creating a mocking file

1. Go to the directory ```hyped-2020/tst/src/<ModuleYouWishToTest>```
2. Create the files ```<NameOfTest>.test.cpp``` and ```<NameOfTest>.test.hpp```
3. At the top of the header file you must include both the google test and google mock librarie
4. Now go to ```Test.files``` which should be in ```hyped-2020/tst/src/``` and add the name of the .cpp file from step 2 - with its container under the sources - followed by a backslash 

#### For Example

If I wished to create a test file for which required mocking the config in utils then each step would look like:
1. ```hyped-2020/tst/src/utils```
2. ```config.test.cpp``` and ```config.test.hpp```
3. At the top of ```config.test.hpp``` I have ```#include "test/gtest.h"``` and ```#include "mock/gmock.h"```
4. Under ```SRCS := \``` I have ```utils/config.test.cpp```

## Mocking Fundamentals 

### Mocking in the Header

In the header file you need to create a mock of the class/object you wish to mock. **You can only mock the functions of a class/object that are virtual!** If a function is not virtual then it means that it is an essential part of the system and you should not be mocking it. 

Template for mocking:
```cpp
class Mock<ClassName> : public <ClassName>
{
  public:
    MOCK_METHOD(<ReturnType>, <MethodName>, (<Args...>), (override));
};
```

### Mocking in the C++ file

In this file you can include test fixtures, individual unit tests and anything else that can be done as before but now you can also add mocks. 

#### Expectations

There are two main types of "assertions" for mocking

```ON_CALL ```

This defines what happens when a mock method is called, but doesn't imply any expectation on the method being called.

```EXPECT_CALL```

This defines the behaviour but also sets an expectation that the method will be called with the given arguments, for the given number of times, and in the given order. This adds a lot of constraints to the call making you more prone to missing edge cases. 

You can also specify how many times you wish for a method to be called as well as what it should return and other exciting possibilities which we encourage you to explore here: https://github.com/google/googletest/blob/master/googlemock/docs/cheat_sheet.md

### Mock Test Anatomy

The possibilities for what you can do here are endless but the majority of the time you will be following the same template:

```cpp
TEST(<TestFixtureName>, <UnitTestName>)
{
  // Establish any mocks you need to use here E.g
  MockHypedMachine hypedMachine;

  // Have any calls you are using here, looking something like this
  // EXPECT_CALL(<MockMackingTheCall>, <FunctionBeingCalled>(<Argument>)).<MANY_OPTIONAL_CONSTRAINTS>; E.g
  EXPECT_CALL(hypedMachine, year(2020));

  // Now construct whatever objects you are using for the test
  // (If not already made in a test fixture) E.g
  CompWinner compWinner(&hypedMachine);

  // Now you have your assertions E.g
  EXPECT_TRUE(compWinner.year(2020));
}

