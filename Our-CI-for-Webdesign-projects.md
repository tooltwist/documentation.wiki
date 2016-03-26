Previous: [[Our CI for Java projects]]  Next: [[Our CI for Java projects]]  

# Overview

We've been using Continuous Integration (CI) to build our JAR files since around ToolTwist v8.3 (2014?).

The flow is quite simple: every time the source code of an extension project is checked into Github, CircleCI is notified. CircleCI pulls the source code from Github and builds the JAR files. If there are unit tests exist they are run, and then the JAR files are published to Artifactory, where they can be pulled down during application builds.


![2016-03-22-devops-webdesign](https://cloud.githubusercontent.com/assets/848697/14060225/770ee026-f398-11e5-8e72-f43986a0067f.png)


  



## The Steps


#### Step 1 - Start the Designer
Web Designers can start the Designer using the **ToolTwist CLI** from the Terminal. To do this you may need to get a `tooltwist.js` file from the project team and place it in a new directory. A good place to put it is in /Development/<projectname>.

    $ cd /Development/myProject
    $ tooltwist designer

This will download all the required dependencies and run the Designer.

  ![2016-03-26_cli](https://cloud.githubusercontent.com/assets/848697/14059881/47490be8-f38c-11e5-9033-bf40483558cd.png)

Programmers can run the Designer from within Eclipse, as shown in [[Our CI for Java projects]].


#### Step 2 - Make changes to the web design
One the Designer starts, it can be accessed from the browser.

![2016-03-26_designer](https://cloud.githubusercontent.com/assets/848697/14059878/39c8c3be-f38c-11e5-9f41-bf658461c397.png)


#### Step 3 - Save your changes
Changes can be saved to our source code repository using the [GitHub for Mac](https://desktop.github.com/) application:  

![2016-03-26_github_for_mac](https://cloud.githubusercontent.com/assets/848697/14059897/d25dc08e-f38c-11e5-8a7c-412ee9e2f023.png)  

Developers can use *egit*, as mentioned in [[Our CI for Java projects]].



#### Step 4 (Invisible) - Github
The project can be seen at [Github](http://github.com), our source code repository:  

![2016-03-26_github](https://cloud.githubusercontent.com/assets/848697/14059900/f5ddde04-f38c-11e5-9af2-69dddd62e88e.png)



#### Step 5 (Invisible) - Continuous Integration
The push to Github triggers a build of the project at [CircleCI](http://circleci.com), our Continuous Integration service:  

![2016-03-26_circleci](https://cloud.githubusercontent.com/assets/848697/14059910/278a7fe8-f38d-11e5-8095-cc164d0062d5.png)



#### Step 6 (Invisible) - Publishing to Docker Hub
When the building and testing succeeds, the resulting Docker image files is pushed to [Docker Hub](http://hub/docker.com).

![2016-03-26_dockerhub](https://cloud.githubusercontent.com/assets/848697/14060071/7d8bb542-f392-11e5-899a-d331786ef8a1.png)

From here the image can be used to start containers for testing, UAT, staging and production.

## Extra Information

The CI process is controlled by a file circle.yml.

    machine:
      java:
        version: oraclejdk8
      node:
        version: 0.10.33
      services:
        - docker
      environment:
        JAVA_OPTS: -Xmx2g
        GRADLE_OPTS: -Xmx2g
    
    dependencies:
      override:
        - npm install -g tooltwist
        - docker pull tooltwist/docker-base-tooltwist:latest
    
    test:
      override:
        - targets/dockerize/2.createDockerImage
            timeout 1800
        - targets/dockerize/4.tag-image
        - docker login --username=${DOCKER_USERNAME} --password=${DOCKER_PASSWORD} --email=${DOCKER_EMAIL}
        - targets/dockerize/5.publish
    
    general:
      artifacts:
        - targets/dockerize/.tooltwist/do_generate/logs
    