[Slate](https://github.com/tripit/slate) is a great tool for documenting a RESTful API. Slate can be run as a Docker container, avoiding the need to install documentation tools on your desktop machine.

The documentation can be saved as a Github project, and published using the project's GitHub Pages.

The following instructions assume you already have Docker running on your machine. At the time of writing (January 2016) the easiest way to run Docker is by installing Kitematic as part of [Docker Toolbox](https://www.docker.com/docker-toolbox).

### Initial Setup

1. Choose a name for the project.

        $ PROJECT=myproject-api-docs
  
1. Create the project

        $ cd ~/Development  
        $ docker pull tutum/slate
        $ docker run --name slate -d tutum/slate
        $ docker cp slate:/app ${PROJECT}
        $ docker rm --force slate
        $ cd ${PROJECT}

1. Save the project to Github  

  Create a new repo named `tooltwist/myproject-api-docs`, then save this project to that repo:  

        $ git remote rm origin  
        $ git remote add upstream https://github.com/tripit/slate.git  
        $ git remote add origin https://github.com/tooltwist/${PROJECT}.git  
        $ git push -u origin master  

  Notice we've also added a remote named _upstream_, used to upgrade Slate in the future (see below).

1. Create a few nice commands.
   Cut and paste the entire block below into your command line:

        cat > start.sh << END1
        PROJECT=\$(basename \$(pwd))
        docker run -d -p 4567:4567 --name \${PROJECT} -v \$(pwd)/source:/app/source tutum/slate
        END1
        cat > sync.sh << END2
        PROJECT=\$(basename \$(pwd))
        docker exec \${PROJECT} touch /app/source/index.md
        END2
        cat > stop.sh << END3
        PROJECT=\$(basename \$(pwd))
        docker rm -f \${PROJECT}
        END3
        chmod +x start.sh stop.sh sync.sh


## Editing the Documentation

1. Start the Docker container

        $ ./start.sh  

1. Viewing the documentation.

  * Get your Docker IP address using `env | grep DOCKER`.
  * Open the documentation in your browser at (for example): http://192.168.99.100:4567/

1. Update the documentation.

  * Edit `/app/source/index.md` with your favorite editor. A description of the markup commands can be found [here](https://github.com/tripit/slate/wiki/Markdown-Syntax).
  * Refresh your browser page (Cmd-R) to see the updates.
  * If the changes aren't immediately visible, you might need to run `./sync.sh`.

1. Save your changes to Github using normal git commands.

## Publishing your Documentation

https://github.com/tripit/slate/wiki/Deploying-Slate