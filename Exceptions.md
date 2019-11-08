# Exceptions
### BadRequestException
* Thrown when searching for a project and the field provided is given a value of null or an empty string.
### FileSizeTooLargeException
* Thrown when a screenshot, data model or project zip archive exceeds a specified size.
### InvalidStatusException
* Thrown when a project's status is invalid (i.e. not pending, approved or denied).
### ProjectNotAddedException
* Thrown when a project fails to be added to the embedded database.
### ProjectNotFoundException
* Thrown when trying to find, update, or delete a project and the ID does not match any ID found in the embedded database.
### SubversionAttemptException
* Thrown when a request attempts to subvert the gateway by accessing this service without an RPM_ZUUL_ACCESS_HEADER.