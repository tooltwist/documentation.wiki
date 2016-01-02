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




### Running in Docker

        $ docker pull tutum/slate
        $ docker run --name slate -d tutum/slate
        $ docker cp slate:/app myproject-api-docs
        $ docker rm --force slate
        $ cd myproject-api-docs/

        $ docker run -d -p 4567:4567 --name myproject-api-docs -v $(pwd)/source:/app/source tutum/slate

        $ docker exec myproject-api-docs touch /app/source/index.md


* pullimage
* get app directory
* restart with volume


