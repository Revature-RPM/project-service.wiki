## About
Unit tests are important in order to provide a concrete structure within the application that the code currently implemented works the way intended. Writing unit tests is a requirement for the auth-service and project-service for any new method created. Unit tests are currently running with the `Theories.class` and integration tests are using `SpringRunner.class`.

# Code Style
## File Name
The naming of a file should describe what type of Test Suite is being tested within the file and should be responsible for an entire class.
### Convention
```
(TestingClassFileName)TestSuite
```
## Method Name
A single test will have a single purpose once created and will provide us insight if that test fails. If a test fails, the developer should know what may the problem be within the method that is testing or being tested. A test name should let a developer know what the tested method is and what it's purpose. In order to be consistent and concise with tests, we can created a naming convention for tests to convey this information so that only details will be in the java documentation.
### Convention
```
T_testedMethodName_Purpose[Optional Parameter that is being tested](Parameters) {
   // Code here
}
```
### Test Purposes
* Valid - Testing if the method works as intended
* Invalid - Testing if the method can handle invalid parameter or returns from methods within
* Empty - Testing if the method can handle an Empty parameter or object (Requires Parameter Name)
* Null - Testing if the method can handle a null parameter or object (Requires Parameter Name)
* Positive - Testing if the method can handle a positive number (Requires Parameter Name)
* Negative - Testing if the method can handle a negative number (Requires Parameter Name)
* Zero - Testing if the method can handle a number that is zero (Requires Parameter Name)
## Formatting
The code within must comply with the **Google-Format-Style** for ALL code within each method.  A method must have all of it's variable creations, conditional returns, and whens should be structured with others of the same type being in ordered respectfully.
# Test Suites
## Theory
### What are theories?
The theory class was included in the release of JUnit4 and is used specifically with unit testing. Unit tests normally run once and upon exiting, give the status of either Pass or Fail. The problem with that is if we have 1 test for each parameter, we will end up having to write several tests of one method to check all it possible outcomes and branches. The Theory class allow us to write tests that will re-run based on the data points passed within its argument list and all the use cases of those data points.
### How to use theories?
* Runner - On top of the Test Suite Class, there should be the annotation `@RunWith(Theories.class)` to show that this Test Suite will be using the Theories runner.
* Data Point - Creating use cases for a parameter is how a Theory test will re-run the tests. In order to create these use cases, an array of the type that will be used as an argument must be created with the annotation and the name of the data point`@DataPoints("Name goes here")`. Initializing the array is how we establish the test cases for the parameter. Each test case will be a single object within the array.
* Test Signature - A theory test must have the annotation `@Theory` above them in place of `@Test`. Within the argument list, pass in parameters that are to be tested in different uses within. Before that parameter, write the annotation `@FromDataPoints("DataPoint Name here)` which define the use cases that the parameter will be set equal to on each re-run of the test.
### Examples
```
@DataPoints("Integer Cases")
private static Integer[] intCases = {null, 1};
```
```
@Theory
method(@FromDataPoints("Integer Cases") Integer input)
```
# Integration Test
## SpringRunner
### What is SpringRunner?
### How to use SpringRunner?
### Examples
## Help
### [Theories](https://junit.org/junit4/javadoc/4.12/org/junit/experimental/theories/Theories.html)
### [Spring Runner](https://docs.spring.io/spring/docs/current/javadoc-api/org/springframework/test/context/junit4/SpringJUnit4ClassRunner.html)
```
                                                ^
                                              /   \
                                             /     \
                                             \     /
                                              \   /
                                                v
```