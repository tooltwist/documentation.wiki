#### Pre-requisites
Before starting, you'll need these technologies installed on your machine:
* gradle
* ImageMagick
* MySQL (if you wish to use traditional ToolTwist security)


#### Setup for Gradle

Create a location for you application specific repository. When you publish extension projects they will be added here.

    $ mkdir -p ~/Development/gradle-repo

Unzip the tooltwist repository files into a directory on your own machine, or on a shared drive for use by all developers.

    $ cd ~/Development
    $ unzip tooltwist-repo-8.3.1.zip

Create a file named ***~/.gradle/gradle.properties***, replacing the paths to your home directory:

    localRepo=/Users/philipcallender/Development/gradle-repo

    PROPERTY_LOCAL_REPOSITORY=file://Users/philipcallender/Development/gradle-repo
    PROPERTY_TOOLTWIST_REPOSITORY=file://Users/philipcallender/Development/tooltwist-repo

#### Eclipse
Install a standard J2EE version of Eclipse. While preparing this wiki page we used `eclipse-jee-kepler-SR1-macosx-cocoa-x86_64.tar` on OSX and installed it at `~/Tools/eclipse-kepler`.

Start Eclipse, and create a new workspace, for example at `~/Development/Tooltwist-8.3.1`.

Install Github integration using instructions [here](http://eclipse.github.com).


#### Download the demo project
In the clean Eclipse workspace, select File->import->Git->Projects from Git