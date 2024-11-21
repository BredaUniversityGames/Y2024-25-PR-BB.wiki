# General
The Engine utilizes Google Test as a Unit Testing framework, compiling and running all the registered tests

# Running The Tests
1. Specifying the CMake option `ENABLE_TESTS` (which by default is ON, but should be disabled for deployed builds), Google Test and all the unit tests will be compiled into a dedicated UnitTests executable, alongside the engine.
2. Run this executable manually or through CLion's Test explorer and you are in!

# Writing more tests

All tests should either be placed under the global `tests` folder or, preferably, under a `tests` folder inside a module (if your unit tests are testing a specific module, which is the usual case). Create a source file, include google test and your required headers and then you can write your tests.

Learn more about Google Test syntax here before starting though: [Testing Reference](https://google.github.io/googletest/reference/testing.html), [Asserts Reference](https://google.github.io/googletest/reference/assertions.html). 

Test Suites represent a category or group of tests. Each category should relate to a specific feature / data structure / module. A test name should be representative of what the test checks, like a specific edge case or set of inputs. Keep tests short and plentiful.

What follows is a small example of a file with unit tests (use as a template if unsure):

```c++
#include <gtest/gtest.h> //Don't forget to include google tests

#include <array>
#include <algorithm>

TEST(AlgorithmTests, Sorting)
{
    std::array<int, 9> numbers = { 3, 5, 6, 2, 1, 0, -4, 4, 4 };
    std::array<int, 9> expected_sorted = { -4, 0, 1, 2, 3, 4, 4, 5, 6 };

    std::sort(numbers.begin(), numbers.end());

    //Checks if the numbers where sorted as expected, otherwise the test fails
    EXPECT_EQ(numbers, expected_sorted);
}

TEST(AlgorithmTests, MaxAndMinElement)
{
    std::array<int, 9> numbers = { 3, 5, 6, 2, 1, 0, -4, 4, 4 };

    EXPECT_EQ(*std::min_element(numbers.begin(), numbers.end()), -4);
    EXPECT_EQ(*std::max_element(numbers.begin(), numbers.end()), 6);
}

TEST(ShouldBeCommented, GuaranteedFail)
{
    EXPECT_TRUE(false) << "You can type error messages in your expects";
    ASSERT_TRUE(false) << "Maybe place these inside a comment again so tests pass";
}
```

Google Test contains many more capabilities like Test Fixtures, Mocking, etc... This guide will be expanded if these features prove useful in the context of the project.