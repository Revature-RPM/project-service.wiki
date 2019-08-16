Welcome to the project-service wiki!

# Objective

This service provides our application with the functionality to process client-side input through exposed endpoints in a RESTful manner. User input explicitly references the `project-service` endpoints, passes JSON information, and then gets, adds, updates, or deletes project information on the persistence-side.

# Complete and Incomplete Functionality

The following is a list of tasks that need to be completed, the items that are checked have been completed:

- [x] A trainer or admin can add a new project.
- [x] A trainer or admin can retrieve all projects.
- [x] A trainer or admin can retrieve specific projects.
- [x] A trainer or admin can update a specific project.
- [x] An admin can delete a specific project.
- [x] An admin can update the status of a specific project.
- [x] Spring Security implementation to protect endpoints from direct access
- [ ] Implement Swagger for API documentation
- [ ] Trainer shouldn't be a string, but it should take in multiple trainer objects that is retrieved from a UserService(Not implemented).
- [x] Include transactional annotations to specify propagation and isolation levels on ProjectService.
- [ ] When you download or upload screenshots or zip files meaningfully exceptions must be thrown.
- [ ] Screenshots are saved within file system. It should only be saved temporarily then deleted.
- [ ] Patch method to upload the zip file and screenshots.
- [x] ProjectDTO should have a builder pattern to reduce complexity of this object's creation.

# Spring Security

The `project-service` employs Spring Security which allows us to restrict endpoints based on whether or not the use has a JWT (JSON Web Token) in the Authorization Header of the request. More information on Spring Security can be found [(HERE)](https://github.com/Revature-RPM/auth-service/wiki/Spring-Security).

# Embedded MongoDB

Incorporates MongoDB into the application. Allows the embedded database to be created when the application is launched and saves tables into memory. Records in tables can easily be exposed through those endpoints. When the application is closed, the database is removed from memory.

# Screenshot Upload

When you submit a project you can include screenshots from your production application. The service expects zero or more `MultipartFile`s in the `screenShots` of `FormData` you POST to `/projects/`. Within the project object returned within the body of the response, expect `screenShots` to have URLs for your images, stored in a remote S3 bucket.

# Zip Upload

When you submit a project you should include one or more URLs for your project's GitHub repositories. The service expects them in the `zipLinks` of `FormData` you POST to `/projects/`. Within the project object returned within the body of the response, expect different `zipLinks` having URLs for zip archives of each of your repositories, stored in a remote S3 bucket.
