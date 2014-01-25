#### Pre-requisites
Before starting, you'll need these technologies installed on your machine:
* gradle
* ImageMagick
* MySQL (if you wish to use traditional ToolTwist security)
* Tomcat

#### Setup for Gradle

Create a location for you application specific repository. When you publish extension projects they will be added here.

    $ mkdir -p ~/Development/gradle-repo

Unzip the tooltwist repository files into a directory on your own machine, or on a shared drive for use by all developers.

    $ cd ~/Development
    $ unzip tooltwist-repo-8.3.1.zip

Create a file named *~/.gradle/gradle.properties*, replacing the paths to your home directory:

    localRepo=/Users/philipcallender/Development/gradle-repo

    PROPERTY_LOCAL_REPOSITORY=file://Users/philipcallender/Development/gradle-repo
    PROPERTY_TOOLTWIST_REPOSITORY=file://Users/philipcallender/Development/tooltwist-repo

#### Eclipse
Install a standard J2EE version of Eclipse. While preparing this wiki page we used `eclipse-jee-kepler-SR1-macosx-cocoa-x86_64.tar` on OSX and installed it at `~/Tools/eclipse-kepler`.

Start Eclipse, and create a new workspace, for example at `~/Development/Tooltwist-8.3.1`.

If you wish to use Github, instructions can be found [here](http://eclipse.github.com). You might need to use `Help->Eclipse Marketplace->Installed` update EGIT first.


### Install the ToolTwist wizard
(At the time of writing the wizard has not been updated to v8.3)

ZZZZ




### Creating the Web Server project
1. _Help->Cheat Sheets...->ToolTwist->Creating / Recreating the ttsvr project_.

2. Add a file ttsvr/src/main/webapp/WEB-INF/web.xml containing [something like this](https://github.com/tooltwist/documentation/wiki/Example-web.xml-for-v8.3). Note that the TOOLTWIST_HOME defined at the bottom of the file must be updated.

### Create Tomcat server
Use _Help->Cheat Sheets->ToolTwist->Tomcat Server Setup_ to define and configure the Tomcat Server.




#### Create configuration files

    $ export TOOLTWIST_HOME=$HOME/Development/Tooltwist-8.3.1/tooltwist
    $ mkdir -p $TOOLTWIST_HOME/conf

You then need to create these config files:

- $TOOLTWIST_HOME/conf/filemap.xml  ([example](https://github.com/tooltwist/documentation/wiki/Example-filemap.xml-for-v8.3))  
- $TOOLTWIST_HOME/conf/logback.xml  ([example](https://github.com/tooltwist/documentation/wiki/Example-logback.xml-for-v8.3))  
- $TOOLTWIST_HOME/conf/tooltwist.xml  ([example](https://github.com/tooltwist/documentation/wiki/Example-tooltwist.xml-for-v8.3))



#### Download the demo project

    $ cd ~/Development
    $ mkdir webdesign
    $ cd webdesign
    $ git clone https://github.com/twistresources/ttdemo.git



### Install your extension projects
Existing Project:  
In the clean Eclipse workspace, select *File->Import->Git->Projects from Git->Next->Clone URI->Next*, then enter the URL for you git repository (for example git@github.com:philcal/trackmotion.git).

When it asks for the location to clone the repository, make sure you use your workspace directory, not ~/git.

New Extension Project:  
_Help->Cheat Sheets...->ToolTwist->Creating a ToolTwist project_.


### Create a build.gradle

In your extension project directory, create a file named ___build.gradle___. You can use [this example](https://github.com/tooltwist/documentation/wiki/Example-build.gradle-for-v8.3) as is, and simply update the project dependencies.

You should then be able to compile your project.

    gradle compileJava

To update the Eclipse classpath to match the dependencies, run this command in a terminal in your project directory.

    gradle eclipse

In Eclipse, right click on the project and select _Refresh_, then right click again and select _Properties_.


Libraries - check Apache Tomcat Runtime (use Add Library... if required to add it)


