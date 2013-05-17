To make a Java based library or project available to the public, the best place to place it is in Maven central. From there people can include it in their projects simply by referencing it as a dependancy in their pom.xml file.

***NOTE: by placing a projects on Maven Central it is becoming Open Source, so don't follow these instructions for projects containing proprietary code.***

To search for a project, go to http://search.maven.org.

There are various steps required to list a project on Maven Central.

Firstly a user account needs to be created (we already have one for tooltwist), and then we need to contact the guys at Sonatype each time a new project is added (they maintain the central repository). The following describes the process:

    https://docs.sonatype.org/display/Repository/Sonatype+OSS+Maven+Repository+Usage+Guide

In terms of how to set up your pom.xml, the easiest thing is to copy the pom.xml from the xdata project and make modifications.

Here are a few different build options:

#### mvn clean
Remove files created by a previous build

#### mvn install
Build the project and install it in the local repository (~/.m2/repository/...)


#### mvn release:prepare
This will build the project, submit it to Github and ad a git tag for the version number, and increment the version number in the pom.xml.

#### mvn release:perform
If all goes well with the release:prepare, the project can be submitted to Maven Central using release:perform.

