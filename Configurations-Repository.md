Starting in 2016, Twist Resources is moving towards using a separate configurations repository.

The main purposes of this repository are:

- to create a single starting point for working on a project.
- to create a logical separation of application code and configuration-related files.
- to keep passwords, API Keys, and other sensitive information out of Github.

## Switching to a project

When switching to a project, the steps are:

1. Download the scripts and config files from the config server, into ~/Configs/<project-name>.
1. Run CHECKOUT-PROJECTS if required, to download source code into /Development/projects/<project-name>.
1. Run CHECKOUT-ECLIPSE if required, to download source code into /Development/projects/<project-name>/eclipse-workspace.
1. Run the numeric scripts to run up the application code and docker containers.

With the move to use Docker throughout the application lifecycle - development, testing, staging, production - we now need multiple configurations for each project. The following sections explain the common configurations.


# Development Mode (dev)
This is the standard development mode.


![2016-08-18-configs-dev](https://cloud.githubusercontent.com/assets/848697/17755122/b3fcb308-650a-11e6-89a8-a72b651ee3eb.png)

The database, REDIS, SOLR, and any other support software is run in Docker containers on your local machine.

A video showing this install can be found [here](https://www.youtube.com/watch?v=TJKPFJMgt14) with a wiki [here](https://github.com/twistresources/drinkcircle-webdesign/wiki/Installing-for-development).


# Standalone Designer Mode (cli)
When only the ability to edit the Web Design is required, the ToolTwist CLI can be used to run the Designer in standalone mode.

![2016-08-18-configs-cli](https://cloud.githubusercontent.com/assets/848697/17755136/c5944dba-650a-11e6-9770-0155aa4df0d9.png)

# Extended Development Mode (dev-all)
This is similar to dev, except that other Twist Resources projects may be run from source code rather than in Docker.

***Please note: This mode should only ever be used for debugging. In normal circumstances, each project should be developed and tested independently, usually by a different teams.***

![2016-08-18-configs-dev-all](https://cloud.githubusercontent.com/assets/848697/17755129/bf68f72e-650a-11e6-898f-770802bc455f.png)



# Dockerizing the Application (dockerize)
In this mode the application code is checked out and used to create a Docker image.

![2016-08-18-configs-dockerize](https://cloud.githubusercontent.com/assets/848697/17754147/c31cefba-6505-11e6-95bb-9a8ef42e3c5a.png)

# Testing the Application (test)
In test mode, all parts of the application are run inside Docker. Software used to perform the testing such as Selenium may also run in Docker.

![2016-08-18-configs-test](https://cloud.githubusercontent.com/assets/848697/17754153/c8135a5e-6505-11e6-9bbf-9981c1291e8c.png)


# Staging and Production Configurations (prod)
In production databases, caching and search is provided by Amazon services, so we don't need to run Docker images for these functions.

The volumes used by the application containers are installed from the config server directly to the servers we use for ECS.

![2016-08-18-configs-prod](https://cloud.githubusercontent.com/assets/848697/17755274/a5f32e30-650b-11e6-8695-4ea788d487aa.png)

