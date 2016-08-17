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


## Development Mode
This is the standard development mode.

![2016-08-18-configs-dev](https://cloud.githubusercontent.com/assets/848697/17754137/bc5fdb6a-6505-11e6-864f-3828d8d9464b.png)

The database, REDIS, SOLR, and any other support software is run in Docker containers on your local machine.


## Extended Development Mode
This is similar to dev, except that other Twist Resources projects may be run from source code rather than in Docker.

***Please note: This mode should only ever be used for debugging. In normal circumstances, each project should be developed and tested independently, usually by a different teams.***

![2016-08-18-configs-dev-all](https://cloud.githubusercontent.com/assets/848697/17754142/c06bea8c-6505-11e6-9001-2c477cbc007a.png)


## Dockerizing an Application
In this mode the application code is checked out and used to create a Docker image.

![2016-08-18-configs-dockerize](https://cloud.githubusercontent.com/assets/848697/17754147/c31cefba-6505-11e6-95bb-9a8ef42e3c5a.png)

## Testing an Application
In test mode, all parts of the application are run inside Docker. Software used to perform the testing such as Selenium may also run in Docker.

![2016-08-18-configs-test](https://cloud.githubusercontent.com/assets/848697/17754153/c8135a5e-6505-11e6-9bbf-9981c1291e8c.png)


## Staging and Production Configurations

