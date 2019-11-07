Listed below are the available endpoints for the `project-service` with inputs, outputs, and exceptions.
**NOTE:** The documented request mapping use usage message notation to differentiate between required and optional parameters. You can read more about it [here] <https://en.wikipedia.org/wiki/Usage_message>. A mapping that uses path variables uses {} to denote them.

# Get Mappings
 `/project/q?field=<fieldName>value=[valueName]`
 * requires a valid JWT
 * Field can be
      * status
      * name
      * trainer
      * techStack
      * batch
      * userId
      * all

Values can be any value so long as it can be used to uniquely identify a project and is viable for the corresponding service layer method. An example of an invalid value is using `d8451749883a3a527` as a value parameter for a query with `field=trainer`.
### INPUT
>       {nothing} 
### OUTPUT
> [
>    {
>        "id": "5dc47421197538793c2a1f42",
>        "name": "Project name",
>        "batch": "1810-Oct08-Java",
>        "trainer": "Trainer Name",
>        "groupMembers": [
>            "Member1",
>            "Member2",
>            "Member3"
>        ],
>        "screenShots": [
>            "fake-screen-link"
>        ],
>        "dataModel": [
>            "fake-data-model.sql"
>        ],
>        "zipLinks": [
>            "fake-zip-link1",
>            "fake-zip-link2"
>        ],
>        "description": "A description of the project goes here.",
>        "techStack": "Java/J2EE",
>        "status": "Pending",
>        "userId": 1,
>        "oldProject": null
>    }
> ]
### EXCEPTIONS
>         {
>           400
>           An invalid request was made due to missing fields or values.
>          }

# Retrieve project by ID
 `/projects/id/{id}`
 * requires a valid JWT
### INPUT
>         {id}
### OUTPUT
>         {
>             "id": String,
>             "name": String,
>             "batch": String,
>             "trainer": String,
>             "groupMembers": {
>                 String
>             },
>             "screenShots": {
>                 String 
>             },
>             "dataModel": {
>                 String
>             },
>             "zipLinks": {
>                 String
>             },
>             "description": String,
>             "techStack": String,
>             "status": String,
>             "oldProject": {
>                 Project
>             }
>         }
### EXCEPTIONS 
> {
>    "status": 404,
>    "message": "There is no project with id: {id}, in the database.",
>    "timeStamp": 1573166018047
> }

# Retrieve image resource
 `/project/image-resource`
 * requires a valid JWT
### INPUT
>         {nothing}
### OUTPUT
>         List<Project> {
>             "id": String,
>             "name": String,
>             "batch": String,
>             "trainer": String,
>             "groupMembers": {
>                 String
>             },
>             "screenShots": {
>                 String 
>             },
>             "dataModel": {
>                 String
>             },
>             "zipLinks": {
>                 String
>             },
>             "description": String,
>             "techStack": String,
>             "status": String,
>             "oldProject": {
>                 Project
>             }
>         }
### EXCEPTIONS 
>         {
>             404
>             There is no project with userId: {userId}, in the database.
>             timestamp
>         }

# Retrieve projects by name
 * **[GET] "/projects/name/{name}"**
 * requires a valid JWT
### INPUT
>         {name}
### OUTPUT
>         List<Project> {
>             "id": String,
>             "name": String,
>             "batch": String,
>             "trainer": String,
>             "groupMembers": {
>                 String
>             },
>             "screenShots": {
>                 String 
>             },
>             "dataModel": {
>                 String
>             },
>             "zipLinks": {
>                 String
>             },
>             "description": String,
>             "techStack": String,
>             "status": String,
>             "oldProject": {
>                 Project
>             }
>         }
### EXCEPTIONS
>         {
>             404
>             There is no project named: {name}, in the database.
>             timestamp 
>         }

# Retrieve projects by batch 
 * **[GET] "/projects/batch/{batches}"**
 * requires a valid JWT
### INPUT
>         {batch}
### OUTPUT
>         List<Project> {
>             "id": String,
>             "name": String,
>             "batch": String,
>             "trainer": String,
>             "groupMembers": {
>                 String
>             },
>             "screenShots": {
>                 String 
>             },
>             "dataModel": {
>                 String
>             },
>             "zipLinks": {
>                 String
>             },
>             "description": String,
>             "techStack": String,
>             "status": String,
>             "oldProject": {
>                 Project
>             }
>         }
### EXCEPTIONS 
>         {
>             404
>             There is no project associated with batch: {batch}, in the database
>             timestamp
>         }

# Retrieve projects by status
 * **[GET] "/projects/status/{status}"**
 * requires a valid JWT
### INPUT
>         {status}
### OUTPUT
>         List<Project> {
>             "id": String,
>             "name": String,
>             "batch": String,
>             "trainer": String,
>             "groupMembers": {
>                 String
>             },
>             "screenShots": {
>                 String 
>             },
>             "dataModel": {
>                 String
>             },
>             "zipLinks": {
>                 String
>             },
>             "description": String,
>             "techStack": String,
>             "status": String,
>             "oldProject": {
>                 Project
>             }
>         }
### EXCEPTIONS
>         {
>             404
>             There are currently no projects with status: {status}, in the database
>             timestamp 
>         }

# Add a project
 * **[POST] "/projects/"**
 * requires a valid JWT
### INPUT
>         {
>             "name": String,
>             "batch": String,
>             "trainer": String,
>             "groupMembers": {
>                 String
>             },
>             "screenShots": {
>                 MultipartFile
>             },
>             "zipLinks": {
>                 String
>             },
>             "description": String,
>             "techStack": String,
>             "status": String
>         }
### OUTPUT
>         {
>             "id": String,
>             "name": String,
>             "batch": String,
>             "trainer": String,
>             "groupMembers": {
>                 String
>             },
>             "screenShots": {
>                 String 
>             },
>             "dataModel": {
>                 String
>             },
>             "zipLinks": {
>                 String
>             },
>             "description": String,
>             "techStack": String,
>             "status": String,
>             "oldProject": {
>                 Project
>             }
>         }
### EXCEPTIONS    
>         projectDTO.getBatch == null
>         {
>             400
>             The batch input cannot be null when adding a project
>             time
>         }

>         projectDTO.getName == null
>         {
>             400
>             The name input cannot be null when adding a project 
>             time 
>         }

>         projectDTO.getTechStack == null
>         {
>             400
>             The tech stack input cannot be null when adding a project 
>             time 
>         }

# Update project info
 * **[PUT] "/projects/{id}"**
 * requires a valid JWT
### INPUT
>         {id}
>         {
>             "name": String,
>             "batch": String,
>             "trainer": String,
>             "groupMembers": {
>                 String
>             },
>             "screenShots": {
>                 String 
>             },
>             "dataModel": {
>                 String
>             },
>             "zipLinks": {
>                 String
>             },
>             "description": String,
>             "techStack": String,
>             "status": String,
>             "oldProject": {
>                 Project
>             }
>         }
### OUTPUT
>         true if the project updated 
### EXCEPTIONS
>         if project id doesn't exist 
>             {
>                 404
>                 Project with id: {id}, cannot be found to update this project
>                 timestamp 
>             }

>         if the status is not a valid status (NEEDS TO CHANGE TO A DIFFERENT CODE)
>             {
>                 400
>                 Status: {status}, is unacceptable. 
>                 timestamp  
>             }

# Delete a project
 * **[DELETE] "/projects/id/{id}"**
 * requires a valid JWT
### INPUT
>         {id}
### OUTPUT
>         true if deleted 
### EXCEPTIONS
>         {
>             404
>             Project with the id: {id}, cannot be found to delete this project.
>             timestamp
>         }

# Submit an Edit Request
 * **[POST] "/projects/edit/{edit}"**
 * requires a valid JWT
### INPUT
>         {
>             "name": String,
>             "batch": String,
>             "trainer": String,
>             "groupMembers": {
>                 String
>             },
>             "screenShots": {
>                 MultipartFile
>             },
>             "zipLinks": {
>                 String
>             },
>             "description": String,
>             "techStack": String,
>             "status": String
>         }
### OUTPUT
>     true if edit request successful
      