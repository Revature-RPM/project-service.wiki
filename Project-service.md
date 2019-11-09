# Creating New Projects

Upon submitting a project via a POST request, the request will be routed to the ProjectController. The project controller creates a project from a projectDTO, which will be used to create a new project after some additional processing. After passing the projectDTO to the service layer, a new project is created from a projectBuilder that uses the DTO's properties (`Project.java` uses the [builder design pattern](https://en.wikipedia.org/wiki/Builder_pattern)). For the data model(s), screenshot(s) and zip link(s) provided, a check is performed to ensure the expected maximum file size is not exceeded. Any violations result in a FileSizeTooLarge exception and the project not being added. Otherwise, each is stored in an S3 bucket. The URL(s) to the file(s) is stored in the corresponding list belonging to project. Lastly, all of the project's properties are validated before it is saved to the embedded MongoDB database. Should any field be invalid, a ProjectNotAddedException will be thrown. The project is returned to the front-end after creation.

# Updating Projects

Only **admins**  can update projects. Projects can be updated by sending a valid project as a PUT request. The fields will be validated before the project is updated in the database. Should any field be invalid, a boolean value of false will be returned.

# Deleting Projects

Projects can be deleted by sending a valid ID as a DELETE request. The fields will be validated before the project is deleted. Should any field be invalid, a boolean value of false will be returned.

# Data Models, Screenshots and Zip  Upload

Submitting a project requires screenshots, a datamodel, and zipLinks. The service expects one or more screenshot(s), data model(s) and URLs to a project's GitHub repository in the `screenShots`, `dataModels` and `zipLinks` of FormData, respectively. Upon pressing the `Submit` button on the project submission page, screenshots and data models are sent as MultipartFiles in a POST request to `/project/`. Links are sent as comma separated strings. Successful project submission returns a new project, which contains URLs for screenshots, data models and zip archives.

# Data Models, Screenshots and Zip Download 

When a request is made from the codebase viewer in the front-end to view a file, the request is passed to the appropriate endpoint and then the controller passes this request off to the appropriate service. The service searches for a project by the provided project ID. Once found, the project object's `project.getScreenShots()`, `project.getDataModels` and `project.getZipLinks` methods are invoked to get the respective URLs. Each URL is then split, `website/bucket/keyName` to extract the key's name. That key name is passed to the Storage service to download the file, `downloadFile(keyName)` from the S3 bucket. The file is then returned as a stream of bytes to the controller, which converts the file to its proper representation (with the exception of `Screenshots`). `ZipLinks` are returned to the front-end as an array of bytes. while `dataModel` is returned as a stream of bytes. Screenshots are currently sent back as a stream of ASCII values that go from 0 to 127 and then overflow to -128.