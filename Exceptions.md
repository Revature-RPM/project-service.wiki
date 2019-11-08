# Exceptions
### BadRequestException
* Thrown when searching for a project and the field provided is given a value of null or an empty string.
### InvalidStatusException
* Thrown when a project's status is invalid (i.e. not pending, approved or denied).
### SubversionAttemptException
* Thrown when a request attempts to subvert the gateway by accessing this service without an RPM_ZUUL_ACCESS_HEADER.
### FileSizeTooLargeException
* Thrown when a screenshot, data model or project zip archive exceeds a specified size.
### ProjectNotAddedException
* Thrown when a project fails to be added to the embedded database.
### ProjectNotFoundException
* Thrown when trying to find, update, or delete a project and the ID does not match any ID found in the embedded database.