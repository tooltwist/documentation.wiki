Artifactory is an open source repository manager, that stores the JAR files used by Gradle or Maven.

Artifactory provides several roles:

- a repository where we can publish the jars of ToolTwist and our projects.
- a cache for jar files that can be placed on the local network, removing the need for everyone to download the same jars from slow remote repositories.
- to simplify build configurations by provide a single 'virtual' repository, that actually refers to multiple remote repositories.
- providing access to control, to limit access to the JARs of private projects.

Artifactory has an administration web interface.


#### Our configuration
ToolTwist jars are stored at http://repo.tooltwist.com/artifactory. They are uploaded to a repo named _tooltwist_, and projects that use ToolTwist can access it and other jars via a repo named _gradle_.

To provide local caching in the office, we will be setting up a server on Parakeet, but this isn't available yet (Phil 2014-06-01).


#### Developer configuration

1. Install gradle on your machine.

1. Create ~/.gradle/gradle.properties

      artifactory_user=deployer
      artifactory_password={DESede}NHQy0vlg4pUDMRBUsJ96nA==
      artifactory_repo=http\://repo.tooltwist.com/artifactory

These are examples only. Ask the artifactory administrator for a user name. To get the encrypted password, log into artifactory and click on your name next to _Logged in as_. Enter your password and press the _Unlock_ button. You encrypted password will be displayed.

1. Copy the configuration of an existing gradle project. Note that the lines 

---