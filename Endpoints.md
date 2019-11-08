Listed below are the available endpoints for the `project-service` with inputs, outputs, and exceptions.
**NOTE:** The documented request mapping use usage message notation to differentiate between required and optional parameters. You can read more about it [here](https://en.wikipedia.org/wiki/Usage_message). Path variables in mappings are enclosed in braces, `{}`.

<details>
  <summary>Table of Contents</summary>
<p>

1. [GET Mappings](#get-mappings)
     1. [Find by property or all](#find-by-property-or-all)
          1. [Input](#input)
          2. [Output](#output)
          3. [Exceptions](#exceptions)
     2. [Retrieve project by ID](#retrieve-project-by-id)
          1. [Input](#input-1)
          2. [Output](#output-1)
          3. [Exceptions](#exceptions-1)
     3. [Retrieve image resource](#retrieve-image-resource)
          1. [Input](#input2)
          2. [Output](#output-2)
          3. [Exceptions](#exceptions-2)
     4. [Retrieve data models](#retrieve-data-models)
          1. [Input](#input-3)
          2. [Output](#output-3)
          3. [Exceptions](#exceptions-3)
     5. [Retrieve project zip files](#retrieve-project-zip-files)
          1. [Input](#input-4)
          2. [Output](#output-4)
          3. [Exceptions](#exceptions-4)
     6. [Retrieve project's screenshots](#retrieve-project's-screenshots)
          1. [Input](#input-5)
          2. [Output](#output-5)
          3. [Exceptions](#exceptions-5)
2. [POST Mappings](#post-mappings)
     1. [Add a project](#add-a-project)
          1. [Input](#input-6)
          2. [Output](#output-6)
          3. [Exceptions](#exceptions-6)
3. [PUT Mappings](#put-mappings)
     1. [Update project info](#update-project-info)
          1. [Input](#input-7)
          2. [Output](#output-7)
          3. [Exceptions](#exceptions-7)
4. [DELETE Mappings](#delete-mappings)
     1. [Delete a project](#delete-a-project)
          1. [Input](#input-8)
          2. [Output](#output-8)
          3. [Exceptions](#exceptions-8)
</p>
</details>

# GET Mappings
## Find by property or all
 `/project/q?field=<fieldName>&value=[valueName]`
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
>     {
>          "id": "5dc47421197538793c2a1f42",
>          "name": "Project name",
>          "batch": "1810-Oct08-Java",
>         "trainer": "Trainer Name",
>         "groupMembers": [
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
>     }
### EXCEPTIONS
>     {
>          "status": 404,
>          "message": "There is no {field} named: {value}, in the database.",
>          "timeStamp": 1573190567206
>     }

## Retrieve project by ID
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
>      {
>           "status": 404,
>           "message": "There is no project with id: {id}, in the database.",
>           "timeStamp": 1573166018047
>     }

## Retrieve image resource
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
     {
       "timestamp": "2019-11-08T01:03:24.445+0000",
       "status": 500,
       "error": "Internal Server Error",
       "message": "ServletContext resource [/src/main/resources/screenshot.txt] cannot be resolved to URL because it does not exist",
       "path": "/image-resource"
     }

## Retrieve data models
 `/projects/downloads/datamodels/{id}`
 * requires a valid JWT
### INPUT
>         {id}
### OUTPUT
>      -- SQL file content
>     /*******************************************
>     ***** I'm a SQL file that does nothing *****
>     *******************************************/
### EXCEPTIONS
>     {
>         "status": 404,
>         "message": "There is no project with id: 5dc, in the database.",
>         "timeStamp": 1573179780416
>     }

# Retrieve project zip files
 `/projects/downloads/ziplinks/{id}`
 * requires a valid JWT
### INPUT
>         {id}
### OUTPUT
>      A zip file.
### EXCEPTIONS
>     {
>         "status": 404,
>         "message": "There is no project with id: 5dc, in the database.",
>         "timeStamp": 1573179780416
>     }

## Retrieve project's screenshots
 `/projects/downloads/screenshots/{id}`
 * requires a valid JWT
### INPUT
>         {id}
### OUTPUT
>     Screenshots expressed as a byte array.
>     [-119,80,78,71,13,10,26,10,0,0,0,13,73,72,68,82,0,0,1,19,0,0,0,-50,8,6,0,0,0,29,126,-26,-3,0,0,-128,0,73,68,65,84,120,-38,-20,93,7,96,84,85,-42,-66,64,66,7,-23,61,-115,106,-33,-26,-65,-35,-35,-43,117,93,-69,-12,14,-95,-123,-110,100,50,9,85,-79,-126,32,22,80,-41,46,40,8,-88,40,-120,-120,5,27,93,64,81,80,-111,-34,-107,-110,121,109,74,50,-67,-98,-1,-100,123,-33,-76,0,-54,0,65,48,-113,-35,-29,36,-109,-103,55,-17,-67,121,-9,123,-33,105,-33,97,0,-64,12,51,-52,48,-61,-50,-42,-116,-109,96,-104,97,-122,25,96,98,-40,-71,-77,-112,-76,63,45,104,-39,83,59,116,124,119,-19,-32,-79,-99,117,-125,71,-74,-41,15,30,-7,-66,33,-73,-93,-8,-13,-79,93,117,67,-57,-15,-17,-106,-3,105,33,-27,80,117,-29,-100,25,102,-128,73,21,-77,-64,-47,109,13,3,123,55,-76,-13,111,-5,-16,114,-17,-90,55,-1,-20,-7,-28,-71,91,-36,-53,-90,13,116,45,-102,-104,95,-10,-46,-80,-5,-19,-113,-33,-6,-100,125,-22,-33,94,-41,38,93,-2,-95,50,-74,35,104,-90,44,-48,10,90,-125,5...]

### EXCEPTIONS
>     {
>         "status": 404,
>         "message": "There is no project with id: 5dc, in the database.",
>         "timeStamp": 1573179780416
>     }

# POST Mappings
## Add a project
 `/project/`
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
>         projectDTO.getBatch == null or isEmpty()
>         {
>             "status": 400,
>             "message": The batch input cannot be null when adding a project,
>             "timeStamp": 1573179780416
>         }

>         projectDTO.getName == null or isEmpty()
>         {
>             "status": 400,
>             "message": The name input cannot be null when adding a project, 
>             "timeStamp": 1573179780416
>         }

>         projectDTO.getTechStack == null or isEmpty()
>         {
>             "status": 400,
>             "message": The tech stack input cannot be null when adding a project 
>             "timeStamp": 1573179780416
>         }


>         projectDTO.getDescription == null or isEmpty()
>         {
>             "status": 400,
>             "message": Required String parameter 'description' is not present,
>             "timeStamp": 1573179780416
>         }

>         projectDTO.getTrainer == null or isEmpty()
>         {
>             "status": 400,
>             "message": Required String parameter 'trainer' is not present,
>             "timeStamp": 1573179780416
>         }

>         projectDTO.getStatus == null or isEmpty()
>         {
>             "status": 400,
>             "message": Required String parameter 'status' is not present,
>             "timeStamp": 1573179780416
>         }

>         projectDTO.getGroupMembers == null or isEmpty()
>         {
>             "status": 400,
>             "message": Required String parameter 'groupMembers' is not present,
>             "timeStamp": 1573179780416
>         }

>         projectDTO.getDataModel == null or isEmpty()
>         {
>             "status": 400,
>             "message": Required String parameter 'dataModel' is not present,
>             "timeStamp": 1573179780416
>         }

>         projectDTO.getScreenShots == null or isEmpty()
>         {
>             "status": 400,
>             "message": Required String parameter 'Screenshots' is not present,
>             "timeStamp": 1573179780416
>         }

>         projectDTO.getZipLinks == null or isEmpty()
>         {
>             "status": 400,
>             "message": Required String parameter 'zipLinks' is not present,
>             "timeStamp": 1573179780416
>         }

>         projectDTO.getTechStack == null or isEmpty()
>         {
>             "status": 400,
>             "message": Required String parameter 'techStack' is not present,
>             "timeStamp": 1573179780416
>         }

>         projectDTO.getUserId == null or isEmpty()
>         {
>             "status": 400,
>             "message": Required Integer parameter 'userId' is not present,
>             "timeStamp": 1573179780416
>         }

# PUT Mappings
## Update project info
 `/project/{id}`
 * requires a valid JWT
 * Must have role of ADMIN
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
>         {
>             "status": 404,
>             "message": Project with id: {id}, cannot be found to update this project,
>             "timeStamp": 1573179780416
>         }

>         if the status is not a valid status (NEEDS TO CHANGE TO A DIFFERENT CODE)
>         {
>              "status": 400
>              "message": {status}, is unacceptable. 
>             "timeStamp": 1573179780416
>         }

# DELETE Mappings
## Delete a project
 * `/projects/id/{id}`
 * requires a valid JWT
### INPUT
>         {id}
### OUTPUT
>         true if deleted 
### EXCEPTIONS
>         {
>             "status": 404,
>             "message": Project with the id: {id}, cannot be found to delete this project,
>             "timeStamp": 1573179780416
>         }
      