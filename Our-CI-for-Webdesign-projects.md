
## Overview

We've been using Continuous Integration (CI) to build our JAR files since around ToolTwist v8.3 (2014?).

The flow is quite simple: every time the source code of an extension project is checked into Github, CircleCI is notified. CircleCI pulls the source code from Github and builds the JAR files. If there are unit tests exist they are run, and then the JAR files are published to Artifactory, where they can be pulled down during application builds.


![2016-03-22-devops-jars](https://cloud.githubusercontent.com/assets/848697/14059721/e6ee74b8-f386-11e5-8f8b-8ccb745761e8.png)


Next Page: [[Our CI for Java projects]]    



## The Steps

1. The web design is created using the **Designer**:  
![2016-03-26_designer](https://cloud.githubusercontent.com/assets/848697/14059878/39c8c3be-f38c-11e5-9f41-bf658461c397.png)

2A. Web Designers can start the Designer using the **ToolTwist CLI**: 
![2016-03-26_cli](https://cloud.githubusercontent.com/assets/848697/14059881/47490be8-f38c-11e5-9033-bf40483558cd.png)

2B. Developers use **Eclipse** to edit Java code and run the Designer:  
![2016-03-26_eclipse](https://cloud.githubusercontent.com/assets/848697/14059883/6148e798-f38c-11e5-8beb-3e2a801b52ce.png)

3A. Changes can be committing from Eclipse with **egit**:  
![2016-03-26_egit](https://cloud.githubusercontent.com/assets/848697/14059886/91a9d730-f38c-11e5-9a8a-689ef0be9c14.png)

3B. Or can be committed using the **GitHub for Mac** application:  
![2016-03-26_github_for_mac](https://cloud.githubusercontent.com/assets/848697/14059897/d25dc08e-f38c-11e5-8a7c-412ee9e2f023.png)


4. The project can be seen at our source code repository, **Githu*b* (http://github.com):  
![2016-03-26_github](https://cloud.githubusercontent.com/assets/848697/14059900/f5ddde04-f38c-11e5-9af2-69dddd62e88e.png)

5. The push to Github trigger a build of the project at our Continuous Integration service, **CircleCI** (http://circleci.com):  
![2016-03-26_circleci](https://cloud.githubusercontent.com/assets/848697/14059910/278a7fe8-f38d-11e5-8095-cc164d0062d5.png)

6. When the building and testing succeeds, the resulting jar files are pushed to **Artifactory** (http://repo.tooltwist.com), so the widgets, view helpers, and other software can be used by web design projects:
![2016-03-26_artifactory](https://cloud.githubusercontent.com/assets/848697/14059924/74d44bc6-f38d-11e5-81f2-233ffb448217.png)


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
    