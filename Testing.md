_this is still underdevelopment, if you have any issues please reach out on #tech-soft-help and ping @qa-software!_

# Getting Started

## Prerequesites

To run build and run our testing suite, you will need to first install CMake [https://cmake.org/install/](https://cmake.org/install/).

### OSX users
Can use homebrew; `brew install cmake`
### Linux/WSL
`sudo apt install cmake`
### Windows/Cygwin
1. open setup.exe for Cygwin installations
2. select `View->Full`
3. search `cmake`
4. select package `cmake: Cross-platform makefile generation system` in `Devel` category.
5. finish installation

Check CMake was installed by running `cmake --version`

Once installed the first time you execute the tests, it will install GTest for you.

# Overview

## TL;DR

From the base directory of `hyped-2020`;

`make testrunner` will run all tests specified in test/src/Test.files

`make coverage` will run all tests **and** generate a code coverage report

`make lintall` will run the linter over all your code

## Running The Tests

The HYPED repo is split into two sections; `/src` contains the source code, `/test/src` contains testing code.

To build the test suite, from the root of the repo, run `make testrunner`. This compiles the source code into a library, unpacks and builds the all testing libraries; compiles the test files and runs our test suite.

This will produce a binary `testrunner` in the root directory which runs all tests specified in `/test/src/Test.files`

# Writing Tests

### Example fixture test


```c++
/*
 * Checks setStateMachineData correctly updates current state in hyped::data::State
 */
  struct stateMachineTest : public ::testing::Test {
    protected:
      hyped::utils::Logger _log;
      hyped::data::StateMachine _sm;
      Data *_d;
      void SetUp() {
        _d = &Data::getInstance();
        _sm = _d->getStateMachineData();
      }
      void TearDown() {}
  };
  TEST_F(stateMachineTest, state_machine_init) {
    _sm.current_state = hyped::data::State::kAccelerating;
    _d->setStateMachineData(_sm);
    ASSERT_EQ(_d->getStateMachineData().current_state, hyped::data::State::kAccelerating);
  }

```