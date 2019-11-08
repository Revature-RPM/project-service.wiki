Welcome to the project-service wiki!

# Objective

This service provides our application with the functionality to process client-side input through exposed endpoints in a RESTful manner. After sending data to the back-end via FormData or JSON, depending on the endpoint, an action is taken on the storage solution. Possible actions could be getting, adding new, updating existing or deleting projects.

# Spring Security

The `project-service` employs Spring Security which allows us to restrict endpoints based on whether or not the use has a JSON Web Token (JWT) in the Authorization Header of the request. More information on Spring Security can be found [here](https://github.com/Revature-RPM/auth-service/wiki/Spring-Security).

# Embedded MongoDB

The `project-service` incorporates an embedded MongoDB database on the server that is created when the application is launched and saves tables into memory. Records in tables can easily be exposed through endpoints. When the application is closed, the database is removed from memory.

# Data model, Screenshots, and Zip  Upload

Submitting a project requires screenshots, a datamodel, and zipLinks. The service expects one or more screenshot(s), data model(s) and URLs to a project's GitHub repository in the `screenShots`, `dataModels` and `zipLinks` of FormData, respectively. Upon pressing the `Submit` button on the project submission page, screenshots and data models are sent as MultipartFiles in a POST request to `/project/`. Links are sent as comma separated strings. Successful project submission returns a new project, which contains URLs for screenshots, data models and zip archives.

# Data Models, Screenshots, Zip Download 

When a request is made from the codebase viewer in the front-end to view a file, the request is passed to the appropriate endpoint and then the controller passes this request off to the appropriate service. The service searches for a project by the provided project ID. Once found, the project object's `project.getScreenShots()`, `project.getDataModels` and `project.getZipLinks` methods are invoked to get the respective URLs. Each URL is then split, `website/bucket/keyName` to extract the key's name. That key name is passed to the Storage service to download the file, `downloadFile(keyName)` from the S3 bucket. The file is then returned as a stream of bytes to the controller, which converts the file to its proper representation (with the exception of `Screenshots`). `ZipLinks` are returned to the front-end as an array of bytes. while `dataModel` is returned as a stream of bytes. Screenshots are currently sent back as a stream of ASCII values that go from 0 to 127 and then overflow to -128.
