Previous: [[CI for Webdesign projects]] <code>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</code> Next: [[Deployment workflows]]  
  
  

# Overview

The steps below are used by a **Java Programmer** to publish Java widgets and other software as JAR files, simply by saving their changes to Github. 

The flow is quite simple: every time the source code of an extension project is checked into Github, CircleCI is notified. CircleCI pulls the source code from Github and builds the JAR files. If all unit tests pass then the JAR files are published to Artifactory, where they can be pulled down during application builds.

This is now our standard way to prepare and publish Java code so it can be reused by Web Design projects.


![2016-03-22-devops-jars](https://cloud.githubusercontent.com/assets/848697/14060699/1d2b79f2-f3a7-11e5-82e8-c69355bcf263.png)






# The Steps

#### Step 1 - Development using Eclipse
Programers do Java development using the [Eclipse](http://eclipse.org) IDE:

![2016-03-26_eclipse](https://cloud.githubusercontent.com/assets/848697/14059883/6148e798-f38c-11e5-8beb-3e2a801b52ce.png)



#### Step 2 - Widget development and testing
Programmers develop the Java software for widgets and other functionality, and debug their code by running the **Designer** in Eclipse.

![2016-03-26_designer](https://cloud.githubusercontent.com/assets/848697/14059878/39c8c3be-f38c-11e5-9f41-bf658461c397.png)

#### Step 3 - Committing the source code to Github
Changes can be saved to our source code repository from within Eclipse, using the _Git Perspective_:  

![2016-03-26_egit](https://cloud.githubusercontent.com/assets/848697/14059886/91a9d730-f38c-11e5-9a8a-689ef0be9c14.png)

Alternatively, the programmers can commit their changes using Git commands in Terminal, or by using the [GitHub for Mac](https://desktop.github.com/) application:  

![2016-03-26_github_for_mac](https://cloud.githubusercontent.com/assets/848697/14059897/d25dc08e-f38c-11e5-8a7c-412ee9e2f023.png)  


#### Step 4 (Invisible) - Github

The project can be seen at [Github](http://github.com/twistresources), our source code repository:
  
![2016-03-26_github](https://cloud.githubusercontent.com/assets/848697/14059900/f5ddde04-f38c-11e5-9af2-69dddd62e88e.png)

#### Step 5 (Invisible) - Continuous Integration
The push to Github triggers a build of the project at [CircleCI](http://circleci.com), our Continuous Integration service:  

![2016-03-26_circleci](https://cloud.githubusercontent.com/assets/848697/14059910/278a7fe8-f38d-11e5-8095-cc164d0062d5.png)



#### Step 6 (Invisible) - Publishing to Artifactory
When the building and testing succeeds, the resulting jar files are pushed to **Artifactory** (http://repo.tooltwist.com), so the Java software can be used by web design projects:

![2016-03-26_artifactory](https://cloud.githubusercontent.com/assets/848697/14059924/74d44bc6-f38d-11e5-81f2-233ffb448217.png)



## Extra Information
[[CI for Java projects (Advanced)]]  

