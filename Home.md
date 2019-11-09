Welcome to the project-service wiki!

# Objective

This service provides our application with the functionality to process client-side input through exposed endpoints in a RESTful manner. After sending data to the back-end via FormData or JSON, depending on the endpoint, an action is taken on the storage solution. Possible actions could be getting, adding new, updating existing or deleting projects.

# Spring Security

The `project-service` employs Spring Security which allows us to restrict endpoints based on whether or not the use has a JSON Web Token (JWT) in the Authorization Header of the request. More information on Spring Security can be found [here](https://github.com/Revature-RPM/auth-service/wiki/Spring-Security).

# Embedded MongoDB

The `project-service` incorporates an embedded MongoDB database on the server that is created when the application is launched and saves tables into memory. Records in tables can easily be exposed through endpoints. When the application is closed, the database is removed from memory.