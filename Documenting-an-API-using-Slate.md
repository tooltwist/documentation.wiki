[Slate](https://github.com/tripit/slate) is a great tool for documenting a RESTful API.

To install, we use a Docker install following the standard instructions provided at https://github.com/tripit/slate/wiki/Installing-Slate, but they are shortened here for convenience:

1. In Github, create a new repo named `tooltwist/myproject-api-docs`.

1. Clone the slate project, and save it as your own Github repo.

        $ cd ~/Development  
        $ git clone https://github.com/tripit/slate.git myproject-api-docs  
        $ cd myproject-api-docs  
        $ git remote rm origin  
        $ git remote add upstream https://github.com/tripit/slate.git  
        $ git remote add origin https://github.com/tooltwist/ttauth-api-docs.git  
        $ git push -u origin master  


1. See if the `bundler` command exists by typing it on the command line. If it's not there, install it using:

        $ sud gem install bundler  

1. Build Slate.

        $ bundle install  
        $ bundle exec middleman server  




### Initial Setup

1. Create the project

        $ cd ~/Development  
        $ docker pull tutum/slate
        $ docker run --name slate -d tutum/slate
        $ docker cp slate:/app myproject-api-docs
        $ docker rm --force slate
        $ cd myproject-api-docs/

1. Save the project to Github  

  Create a new repo named `tooltwist/myproject-api-docs`, then save this project to that repo:  

        $ git remote rm origin  
        $ git remote add upstream https://github.com/tripit/slate.git  
        $ git remote add origin https://github.com/tooltwist/ttauth-api-docs.git  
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

  * Edit `/app/source/index.md` with your favorite editor.
  * Refresh your browser page (Cmd-R) to see the updates.
  * If the changes aren't immediately visible, you might need to run `./sync.sh`.

  A description of the markup commands can be found [here](https://github.com/tripit/slate/wiki/Markdown-Syntax).

1. Sync to Github using normal git commands.

## Publishing your Documentation

https://github.com/tripit/slate/wiki/Deploying-Slate