# Unit tests

In order to compile the project with the unit tests, you have to install the Boost unit test framework on your computer.

## Test cases
You can divide your test in multiple test cases, for example you can write one test case per method of your class. Each test case is defined like this:
```cpp
    BOOST_AUTO_TEST_CASE(RelevantTestCaseName)
    {
        // Insert code here
    }
```

## About method visibility
You can only test public methods of the class. If you *must* test some private methods, a good idea would be to move these private methods in a new class as public methods (this is what I read on SO mainly, I think this is a good habit).

## The fixture system
The Boost unit test works with a system of fixture. A fixture is a context in which the tests will be executed. You can add public attributes to the fixture, such as
```cpp
    struct MyClassTestsFixture
    {
        size_t myArraySize{20};
    };
```
and `myArraySize` will be available as-is in the test cases code, as if you were writing the code of a method of the fixture. Usually the fixture has at least one attribute, an instance of the tested class.
As well you can use the constructor of the fixture in order to do more complicated context initialization.

## Check macros
Boost give us some macro to perform various forms of checks, I listed some of these here:
* `BOOST_CHECK()`;
* `BOOST_CHECK_EQUAL()`;
* `BOOST_REQUIRE()`;
* `BOOST_REQUIRE_EQUAL()`;

`BOOST_CHECK` tests the expression, and if it is false, it logs it and then continues.
`BOOST_REQUIRE` tests the expression, and if this is false, it stops the current test case. This is used when the following code have no sense if the expression is false.
`*_EQUAL` should be used to check equality between two expressions rather than using `==` because it display useful debug info on the values if the test fails. Note that this variant can be used only if both expressions can be printed with `std::cout` (I don't think this is noted in the Boost doc, but I saw this when compiling my tests on another project).

## Compilation

The tests compilation is inserted inside the global compiling process. To perform the tests, go inside the "bin" directory and execute `./WizardPoker_tests`. Several parameters can be given to the test program including:

+ `--log_level=<all/errors/warnings>` to precise the verbose level (`all` outputs every entering/leaving/test performing/test result);
+ `--catch_system_errors=<no/yes>` default value is `yes`, yet it **must** be set to `no` in order to perform all the tests correctly: anything needing the `Client` class does not work if this is not set. Reason is probably related to the internal implementation of the SFML network management which probably uses `fork` or equivalent and then BOOST panics and stops;
+ others that you may find [here](http://www.boost.org/doc/libs/1_60_0/libs/test/doc/html/boost_test/utf_reference/rt_param_reference.html).
