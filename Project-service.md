# Objective

This service provides our application with the functionality to process client-side input through exposed endpoints in a REST-ful manner. User input explicitly references the project services endpoints, passes JSON information, and then gets, adds, updates, or deletes project information on the persistence-side.

# Embedded MongoDB

Incorporates MongoDB into the application. Allows the embedded database to be created when the application is launched and saves tables into memory. Records in tables can easily be exposed through those endpoints. When application is closed, the database is removed from memory.

# Screenshot Upload

When you submit a project you can include screenshots from your production application. The service expects zero or more `MultipartFile`s in the `screenShots` of `FormData` you post to `/projects`. On the Project object returned from the upload, expect `screenShots` to have URLs for your images, stored in a remote S3 bucket.

# Zip Upload
When you submit a project you should include one or more URLs for your project's GitHub repositories. The service expects them in the `zipLinks` of `FormData` you post to `/projects`. On the Project object returned from the upload, expect different `zipLinks` having URLs for zip archives of each of your repositories, stored in a remote S3 bucket.

# Exceptions
There are two exceptions within the controller of the project-service:
*  ProjectNotFoundException (NOT_FOUND)
*  ProjectNotAddedException (BAD_REQUEST)
*  InvalidStatusException (BAD_REQUEST)

The models for these exceptions can be found in the "com.rpm.exceptions" package. There is also a model for 'ProjectErrorResponses" that can be found in the "com.rpm.models' package. The exceptions are thrown as a result of incorrect id's specified in the endpoints or missing information when adding a project. [More Information](https://github.com/Revature-RPM/project-service/wiki/Exceptions)