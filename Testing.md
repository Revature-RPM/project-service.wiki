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

## **LocalStack AWS Testing**

**LocalStack: Testing AWS Services locally.**
* Software that can be used for mocking AWS cloud services on local machines.
* Accessing AWS services locally, internet connection not required for testing.
* Some LocalStack services are free and S3 is one of them.
* To run LocalStack on a local machine, it is required to install Docker so that the LocalStack runs inside a docker container.

**For Windows 10 Pro: Docker installation:**
1. Install desktop docker on local machine.
     * On windows machine, Windows 10 Pro 64-bit OS is required.
     * Bios level virtualization support should be enabled (Hyper-V).
2. Download the docker-compose.yml file from local stack GitHub: 
            https://github.com/localstack/localstack
3. Change the version of the file to the latest version which is 3.7 (as of 12/13/2019), refer to docker documentation to see which docker version is required.
4. Run docker-compose.yml using the command: “docker-compose up”
5. Next you can run the S3 service on: S3 at http://localhost:4572 
6. Follow https://github.com/localstack/localstack for more AWS services on LocalStack.

**For non-Windows 10 Pro: Install Docker inside Docker ToolBox:**
1. Install ToolBox on your local machine.
2. Disabled Hyper-V for Windows machine.
3. If you are using the toolbox, you need the IP address to access the LocalStack: http://192.168.99.100:4572/                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   

**On LocalStack we can run the following command:**
* “mb bucket-name” to create a new bucket.

**On Docker CLI:**
* “docker-compose down”: shut down the LocalStack application.
* “docker-compose up”: to start it back up.
* The above commands are very useful to restart the LocalStack service.

