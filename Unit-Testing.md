# What is a Unit Test?

A unit test is the smallest possible test for a piece of software; each test only tests one function or method. For example, the state machine may test only one transition based on one condition; or navigation would test the IMU set up and execution in different tests.

## Unit Testing Fundementals

### Assertions

We use _assertions_ in our tests to check if values are as we expect them to be. If an assertion fails then our test fails. 

A basic assertion may check a binay condition;
`ASSERT_TRUE(_data.getBrakesDeployed() == true)` or may test an equality `ASSERT_EQ(squareNumber(2), 4)`.

For each unit test aim to have only one assertion. This is so that each test is only testing one thing at a time, making it easier to hone in on what exactly is failing. 

GTest provides a number of assertions, for more detail check [here](https://github.com/google/googletest/blob/master/googletest/docs/primer.md#assertions). 

### Unit Test Anatomy

We recommend using _test fixtures_ when constructing your test suite. A test fixture is a set of common test; a test fixture lets you perform a set up and tear down before each test is run, saving on repeated code.

If you require to get a data instance in each test, you can add this to a test fixture and it will be run before every test. If you were writing a test the function `setStateMachine`, before each test we would require an instance of the state machine. Rather than running the set up in each function, we add it to `SetUp()` which is run before each test. 

We can also perform actions after each test using `TearDown`; this may include releasing memory or resetting modules.

```cpp
/*
 * Checks setStateMachineData correctly updates current
 * state in hyped::data::State
 */

  struct stateMachineTest : public ::testing::Test {
    protected:
      hyped::utils::Logger _log;
      hyped::data::StateMachine _sm;
      Data *_d;

      // Run before each test
      void SetUp() {
        _d = &Data::getInstance();
        _sm = _d->getStateMachineData();
      }
      void TearDown() {}
  };

  // Define tests
  // Test when we set our state to a valid state,
  // it reflects in the data instance
  TEST_F(stateMachineTest, state_machine_set_to_normal) {
    _sm.current_state = hyped::data::State::kAccelerating;
    _d->setStateMachineData(_sm);
    ASSERT_EQ(_d->getStateMachineData().current_state,
              hyped::data::State::kAccelerating);
  }

  // Test when we set our state to an invalid state, it fails
  // the pod 
  TEST_F(stateMachineTest, state_machine_set_to_incorrect) {
    _sm.current_state = hyped::data::State::InvalidState;
    _d->setStateMachineData(_sm);
    ASSERT_EQ(_d->getStateMachineData().current_state,
              hyped::data::State::CriticalFailure);
  }
```

Unit testing is great for small functions, however it does not work very well on highly coupled code (where your function depends on lots of functions); as a failure may not be attributed to your code, it may result from a failure elsewhere. To solve this we use mocking (at time of writing QA are still looking into the best method for this). 