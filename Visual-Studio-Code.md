# Using Visual Studio Code
## About
Using Visual Studio Code instead of Spring Tool Suite requires set-up and general knowledge of VS Code. The assumption is that you have already set up VS Code for developing Java applications already. If not, please ask Wezley Singleton for access to the _Visual Studio Set-Up_ google documentation. This page will go over setting up VS Code to be able to run instances of all services, handling the formatting of code, and general do's and don'ts.

## Extensions
There is a list of extensions that will **NEED** to be installed in order to run the application. I will list each extension based on the tech-stack that is dependent upon it.

### User Interface/Angular
* Angular Essentials
* Bootstrap 4

### Microservices/Java
* SonarLint
* Spring Boot Dashboard
* (Optional) Trigger Task On Save

## Boot-Up
### Services
After cloning the repos, open up meta-repo in visual studio code. The extensions you have installed should show you two panels below your explorer window named **Spring-Boot Dashboard** and **Sonarlint Rules**. It will take a few seconds to load in all the resources and assets required of the project. Once done loading, you will see that there are spring boot applications within the Spring Boot Dashboard. By right-clicking on one of them, you will see a tool-tip with _start_ and _debug_. You will _start_ all services BESIDES config-service, as it is currently running on a EC2 owned by Revature.
### Angular
You will need to clone the ng-ui repo and open it within Visual Studio Code. Once you have done that, you may open a terminal, either within VS Code or through your file explorer, and type `ng serve --open` to start the application.

## Formatting
### MSA
There are many ways to formatting into Google-Java-Format but the preferred way is using a jar that Google provides.