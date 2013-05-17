To make a Java based library or project available to the public, the best place to place it is in Maven central. From there people can include it in their projects simply by referencing it as a dependancy in their pom.xml file.

***NOTE: placing a projects on Maven Central makes it Open Source.***  
***Don't follow these instructions for projects containing proprietary code.***  

To search for a project, go to http://search.maven.org.

The Central Repository is maintained by the guys at Sonatype. A user account needs to be created with them (we already have one for tooltwist), and we notify them each time a new project is added by submitting a ticket on their issues management system. The guide at https://docs.sonatype.org/display/Repository/Sonatype+OSS+Maven+Repository+Usage+Guide explains the process in detail.

Maven Central requires that repository files are signed. Instructions for how to do this can be found at https://docs.sonatype.org/display/Repository/How+To+Generate+PGP+Signatures+With+Maven. Phil maintains the keychain used to sign ToolTwist projects, and the account with Sonatype.


### Deploying the project
In terms of how to set up your pom.xml, the easiest thing is to copy the pom.xml from the xdata project and make modifications. The following are a few common build commands:

Removes files created by a previous build:

    mvn clean

Build the project and install it in the local repository (~/.m2/repository/...)

    mvn install

Install the current snapshot to Maven Central (not certain about this):

    mvn deploy

Build the project, submit it to Github and ad a git tag for the version number, and increment the version number in the pom.xml.

    mvn release:prepare

If all goes well with the release:prepare, the project can be submitted to Maven Central using release:perform.

    mvn release:perform

### The Staging Repository


### Promoting
The previous build options submit the project to the _staging_ repository. To properly release the new version of the project, you need to _close_ the staging repository and then _release_ the project.

A dashboard to maintain projects and artifacts is provided at https://issues.sonatype.org. Follow the steps in section 8a of the guide to promote from 'staged' to 'released'.

In addition, if it's the first time you've promoted the project you'll need to submit a ticket to Sonatype. See Section 9 of the guide.