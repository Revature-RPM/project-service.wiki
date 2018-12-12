# Objective

This service provides our application with the functionality to process client-side input through exposed endpoints in a REST-ful manner. User input explicitly references the project services endpoints, passes JSON information, and then adds or modifies project information in persistence-side.

# Embedded MongoDB

Incorporates MongoDB into the application. Allows the embedded database to be created when the application is launched and saves tables into memory. Records in tables can easily be exposed through those endpoints. When application is closed, the database is removed from memory. Used for storing projects due to the high file size of images and repo links, high scalability, and better than trying to use complex relational mappings in an SQL database

# Picture Upload

# Zip Upload

# Exceptions
There are two exception handlers located within the controller of the project-service.

    *  + BAD_REQUEST
    *  + NOT_FOUND

These exception handlers are both custom and have models located in the "com.rpm.exceptions" package. If a projects id specified is not correct when performing the different mappings, a NOT FOUND exception will be thrown. A BAD REQUEST exception is thrown when trying to add projects to the database without the required information.


