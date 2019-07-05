# Exceptions
### ProjectNotFoundException
* Thrown when trying to find, update, or delete a project and the id does not match any id found in the embedded database
### ProjectNotAddedException
* Thrown when a project fails to be added to the embedded database
### InvalidStatusException
* Thrown when an invalid status is being passed through