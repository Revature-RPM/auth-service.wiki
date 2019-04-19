Tests were done using JUnit/Mockito for Unit Testing and MockMvc for integration testing. 

## JUnit/Mockito
Unit tests were implemented by testing various scenarios. Currently there exists a wide range of scenarios checking the functionality of the user service methods.

## MockMvc
Integration tests were implemented by testing the controller methods. The auth controller was tested to see how the methods handled the requests and responses. All methods in the auth controller have been tested.

## Test Coverage
Test coverage spans most of the application ranging from general to specific tests such as:
* Auth Service
     * These scenarios check to see if the service methods are able perform their checks and return proper data from the repository. 
* Auth Controller Tests.
     * Integration tests to test how our controller handled the requests and responses. Currently methods in the auth controller are tested.
* Proper method execution.
