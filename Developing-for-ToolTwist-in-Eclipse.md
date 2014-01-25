#### Pre-requisites
Before starting, you'll need these technologies installed on your machine:
* gradle
* ImageMagick
* MySQL (if you wish to use traditional ToolTwist security)
* Tomcat

#### Set up Gradle

Create a location for you application specific repository. When you publish extension projects they will be added here.

    $ mkdir -p ~/Development/gradle-repo

Unzip the tooltwist repository files into a directory on your own machine, or on a shared drive for use by all developers.

    $ cd ~/Development
    $ unzip tooltwist-repo-8.3.1.zip

Create a file named *~/.gradle/gradle.properties*, replacing the paths to your home directory:

    localRepo=/Users/philipcallender/Development/gradle-repo

    PROPERTY_LOCAL_REPOSITORY=file://Users/philipcallender/Development/gradle-repo
    PROPERTY_TOOLTWIST_REPOSITORY=file://Users/philipcallender/Development/tooltwist-repo

#### Install Eclipse
1. Install a standard J2EE version of Eclipse. While preparing this wiki page we used `eclipse-jee-kepler-SR1-macosx-cocoa-x86_64.tar` on OSX and installed it at `~/Tools/eclipse-kepler`.

2. Start Eclipse, and create a new workspace, for example at `~/Development/Tooltwist-8.3.1`.

3. If you wish to use Github, instructions can be found [here](http://eclipse.github.com). You might need to use `Help->Eclipse Marketplace->Installed` update EGIT first.


#### Install the ToolTwist wizard
(At the time of writing the wizard has not been updated to v8.3)

ZZZZ




#### Tomcat Web Server
1. _Help->Cheat Sheets...->ToolTwist->Creating / Recreating the ttsvr project_.

2. Add a file ttsvr/src/main/webapp/WEB-INF/web.xml containing [something like this](https://github.com/tooltwist/documentation/wiki/Example-web.xml-for-v8.3). Note that the TOOLTWIST_HOME defined at the bottom of the file must be updated.

3. In the properties for the project _Deployment Assembly_ should include
  * /src/main/webapp -> /

3. Use _Help->Cheat Sheets->ToolTwist->Tomcat Server Setup_ to define and configure the Tomcat Server.

4. You might need to install a keystore file for Tomcat to provide https (get one from a previous install?). It needs to be placed in _Servers/Tomcat\ v7.0\ Server\ at\ localhost-config/keystore_.


#### Create configuration files

    $ export TOOLTWIST_HOME=$HOME/Development/Tooltwist-8.3.1/tooltwist
    $ mkdir -p $TOOLTWIST_HOME/conf

You then need to create these config files:

- $TOOLTWIST_HOME/conf/filemap.xml  ([example](https://github.com/tooltwist/documentation/wiki/Example-filemap.xml-for-v8.3))  
- $TOOLTWIST_HOME/conf/logback.xml  ([example](https://github.com/tooltwist/documentation/wiki/Example-logback.xml-for-v8.3))  
- $TOOLTWIST_HOME/conf/tooltwist.xml  ([example](https://github.com/tooltwist/documentation/wiki/Example-tooltwist.xml-for-v8.3))



#### Download the demo project

    $ cd ~/Development/ToolTwist-8.3.1
    $ mkdir webdesign
    $ (cd webdesign; git clone https://github.com/twistresources/ttdemo.git)


#### Extension Projects

1. Install your projects
Existing Project:  
In the clean Eclipse workspace, select *File->Import->Git->Projects from Git->Next->Clone URI->Next*, then enter the URL for you git repository (for example git@github.com:philcal/trackmotion.git).

When it asks for the location to clone the repository, make sure you use your workspace directory, not ~/git.

New Extension Project:  
_Help->Cheat Sheets...->ToolTwist->Creating a ToolTwist project_.


2. Create a build.gradle

In your extension project directory, create a file named ___build.gradle___. You can use [this example](https://github.com/tooltwist/documentation/wiki/Example-build.gradle-for-v8.3) as is, and simply update the project dependencies.

3. Compile your project using gradle (run in project directory).

    $ gradle compileJava

4. Update the Eclipse classpath to match the dependencies

    $ gradle eclipse

5. Update classpath in Eclipse
In Eclipse, right click on the project and select _Refresh_, then right click again and select _Properties_.

6. In _Java Build Path->Libraries_ you should see a library for each project dependency. If you see _junit_ or _javaee-api_, delete it from the list.

7. Also under the Libraries tab - check Apache Tomcat Runtime (use Add Library... if required to add it).

8. Under _Deployment Assembly_ you should have:

* /src/main/java -> /
* /WebContent -> /META-INF/resources
* A list of jar files for your dependencies. These may need to be added using _Add...->Java Build Path Entries_.




#### Some Housekeeping
A few directories to keep legacy code happy.

    $ mkdir webdesign/config
    $ mkdir config_plugin
    $ mkdir ttsvr/src/main/webapp
