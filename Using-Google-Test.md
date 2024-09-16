# General
The Engine utilizes Google Test as a Unit Testing framework, compiling and running all the tests under the `tests` folder.

# Running The Tests
1. Specifying the CMake option `ENABLE_TESTS` (which by default is ON, but should be disabled for deployed builds), Google Test and all the unit tests will be compiled into the executable. This also defines the `TESTS_ENABLED` macro for code.
2. Provide the `-T` flag as the first argument when running the executable so that tests will be run instead of the engine. The application returns `0` if all tests succeed, fail otherwise.

# Writing more tests

All tests should be placed inside the `tests` folder. If they are placed under `engine/source`, this will cause the non-test build to break. Learn more about Google Test syntax here: [Testing Reference](https://google.github.io/googletest/reference/testing.html), [Asserts Reference](https://google.github.io/googletest/reference/assertions.html). 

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

Google Test contains many more capabilities like Test Fixtures, Mocking, etc... This guid will be expanded if these features prove useful in the context of the project.