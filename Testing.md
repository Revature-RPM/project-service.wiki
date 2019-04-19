Tests were done using JUnit/Mockito for Unit Testing and MockMvc for integration testing. 

## JUnit/Mockito
Unit tests were implemented by testing various scenarios. Currently there exists a wide range of scenarios checking the functionality of the project service methods, custom authentication filters and project aspects.

## MockMvc
Integration tests were implemented by testing the controller methods. The project controller was tested to see how the methods handled the requests and responses. Exception handlers and the add project method still require testing. All other methods have been tested. 

## Test Coverage
Test coverage spans most of the application ranging from general to specific tests such as:
* Project Service
     * These scenarios check to see if the service methods are able perform their checks and return proper data from the repository. 
* Authentication Filter.
     * These scenarios test for proper filter pass through. 
* Project Aspects.
     * Single test case to check for error occurrence and assert that when called, the exception prints the stack trace.
* Project Controller Tests.
     * Integration tests to test how our controller handled the requests and responses. 
* Proper method execution.
