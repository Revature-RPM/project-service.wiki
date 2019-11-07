## About
Using Visual Studio Code instead of Spring Tool Suite requires set-up and general knowledge of VS Code. The assumption is that you have already set up VS Code for developing Java applications already. If not, please ask Wezley Singleton for access to the _Visual Studio Set-Up_ google documentation. This page will go over setting up VS Code to be able to run instances of all services, handling the formatting of code, and general do's and don'ts.

## Extensions
There is a list of extensions that will **NEED** to be installed in order to run the application. I will list each extension based on the tech-stack that depends on it.

### User Interface/Angular
* Angular Essentials
* Bootstrap 4

### Microservices/Java
* SonarLint
* Spring Boot Dashboard
* Trigger Task On Save

## Boot-Up
### Services
After cloning the repos, open up meta-repo in Visual Studio Code. The extensions you have installed should show you two panels below your explorer window named **Spring-Boot Dashboard** and **Sonarlint Rules**. It will take a few seconds to load in all the resources and assets required for the project. Once done loading, you will see there are spring boot applications within the Spring Boot Dashboard. By right-clicking on one of them, you will see a tool-tip with _start_ and _debug_. You will _start_ all services EXCEPT config-service, as it is currently running on a EC2 owned by Revature.
### Angular
You will need to clone the ng-ui repo and open it within Visual Studio Code. Once you have done that, you may open a terminal, either within VS Code or through your file explorer, and type `ng serve --open` to start the application.

## Formatting
### MSA
There are many ways of formatting into [Google's Java Style](https://google.github.io/styleguide/javaguide.html), but the preferred way is using a JAR that Google provides. This is achievable in two different ways. The preferred way is using a _task.json_ added to the _.vscode_ folder to allow the IDE to do the formatting for us. You may also download the JAR and execute the command for each file you want to convert. That will be fine to format but is less efficient. Below, you will see what the current implementation of the JSON:
## task.json
```
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "Run google java format",
      "type": "shell",
      "command": "java -jar '${workspaceFolder}\\.env-config\\google-java-format-1.7-all-deps.jar' -replace '${file}'"
    }
  ]
}
```

## Break down of task.json
The file is formatted as a JSON object with properties that need to be defined and used. We have the property `version` to use for the type of task.json parser that we will be relying on. There will then be a `tasks` property that will have a list of all our tasks. A single task will be enclosed by `{ }` and have properties with it.
### Break down of task properties
* label - contains the name of the task for usage within the IDE and tasker.
* type - the type of environment needed in order for the command to be ran. ex: python, shell, npm, etc.
* command - the command that will be written/ran in the environment specified in the type.

## Trigger Task On Save
The task, by itself, can not be automatically and must be executed in some way. There are ways to make the task a watcher but it requires a specific linter or formatter that is installed to call the task. As we are using this task to format the file upon save, we can use the extension _Trigger Task On Save_. We set up this trigger through our settings.json OR through the tab bar **File->Preferences->Settings->Extensions->Trigger Task On Save**. Just write the name of the task within the `Selected Task` field. For the final change we need to make in order for this to work needs to be done in the `settings.json`. Underneath the `Tasks` field, click on `Edit in Settings.json` which will open up a new tab with two panes. Scroll all the way to the bottom of the right pane until you get to the end of the json file and replace the triggerTaskOnSave.tasks with the code below:
```
"triggerTaskOnSave.tasks": {
        "build": [
            "**/*.java"
        ],
        "test": [
            "**/*.java"
        ]
    },
```
This will run the task whenever saving a java file. 
# Helpful links
## [Task.json](https://code.visualstudio.com/docs/editor/tasks#_background-watching-tasks)