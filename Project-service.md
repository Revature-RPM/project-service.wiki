# Objective

This service provides our application with the functionality to process client-side input through exposed endpoints in a REST-ful manner. User input explicitly references the project services endpoints, passes JSON information, and then gets, adds, updates, or deletes project information on the persistence-side.

# Complete and Incomplete Functionality
- [x] A trainer or admin can add a new project.
- [x] A trainer or admin can retrieve all projects.
- [x] A trainer or admin can retrieve specific projects.
- [x] A trainer or admin can update a specific project.
- [x] A trainer or admin can delete a specific project.
- [ ] Trainer shouldn't be a string, but it should take in multiple trainer objects that is retrieved from a UserService(Not implemented).
- [ ] Include transnational annotations to specify propagation and isolation levels on ProjectService.
- [ ] When you download or upload screenshots or zip files meaningfully exceptions must be thrown.
- [ ] Screenshots are saved within file system. It should only be saved temporarily then deleted.
- [ ] Patch method to upload the zip file and screenshots.
- [ ] ProjectDTO should have a builder pattern to reduce complexity of this object's creation.

# Exposed Endpoints

Below is a list of exposed endpoints that are accessible from the project service.

**GET**
<br />
Retrieve all projects: "/projects/"
<br />
Retrieve project based on specified id: "/projects/id/{id}"
<br />
Retrieve project based on specified name: "/projects/name/{name}"
<br />
Retrieve project based on specified batch: "/projects/batch/{batch}"
<br />
Retrieve project based on specified status: "/projects/status/{status}"

**POST**
<br />
Add a new project: "/projects/"

**PUT**
<br />
Update and existing project based on specified id: "/projects/{id}"

**DELETE**
<br />
Delete a project based on specified id: "/projects/id/{id}"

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

The models for these exceptions can be found in the "com.rpm.exceptions" package. There is also a model for 'ProjectErrorResponses" that can be found in the "com.rpm.models' package. The exceptions are thrown as a result of incorrect id's specified in the endpoints or missing information when adding a project.
***
