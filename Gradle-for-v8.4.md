

## Gradle configuration at Twist Resources

As discuss [here](https://github.com/tooltwist/documentation/wiki/Artifactory-for-v8.4#introduction), we use two repositories - one that is cloud based, and a local cache server to speed up builds. We _publish_ to the cloud based server, but _resolve_ artifacts (jars, etc) during builds from the local server, which is located in the office.

#### build.gradle


#### gradle.properties
For example:

    #
    #	PLEASE NOTE:
    #
    #	The Gradle build also uses ARTIFACTORY_USER and ARTIFACTORY_PASSWORD,
    #	but DO NOT define them here of they will be saved into version control
    #	where anyone can see them.
    #
    PROJECT_SOURCE_COMPATIBILITY=1.7
    PROJECT_GROUP=com.tooltwist
    
    # Make sure either both are snapshot, or neither are snapshot versions.
    PROJECT_VERSION=5.0.0-SNAPSHOT
    TOOLTWIST_VERSION=8.3.3-SNAPSHOT
    
    # Properties related to publishing this project's artifacts
    PUBLISH_CONTEXTURL=http\://repo.tooltwist.com/artifactory/
    PUBLISH_SNAPSHOT_REPO=rpdata-snapshot-local
    PUBLISH_RELEASE_REPO=rpdata-release-local


#### ~/.gradle/gradle.properties
This file is specific to a particular developer, and is not checked into version control.  

We define the user credentials here because it is not saved to Github, and we define the resolving repo so all projects can be defined in a single place.

    ARTIFACTORY_USER=mary.jones@tooltwist.com
    ARTIFACTORY_PASSWORD={DESede}xxxxxxxxxxxxxxxxxxxxxx==

    RESOLVE_CONTEXTURL=http\://officerepo.local:8081/artifactory/
    RESOLVE_REPO=office-all-in-one



#### settings.gradle
The `setting.gradle` file is often forgotten.  

Simple Projects:  
For most projects it is a good idea to create an empty file named `settings.gradle` in the project directory. This will prevent Gradle from scanning the directory hierarchy to see if the project is a compound project.

Compound Projects:  
If you have an application where you are working on the source of multiple Eclipse projects at the same time, you can define them to Gradle of sub-projects of a single root project. To do this, you place a settings.gradle file in the directory above your project directories.

    //define the root project  
    rootProject.name = 'ttsvr'  
    rootProject.projectDir = new File(settingsDir, 'ttsvr')  
    
    //include sub projects  
    includeFlat 'projectA'  
    includeFlat 'projectB'  
    includeFlat 'projectC'  

You can then specify definitions in your `build.gradle` file like this: `compile project(':projectB')`.  

**In most cases you don't want to do this - it confuses Eclipse and slows builds.**  A better approach seems to be to define the projects as simple projects, then after importing the Gradle dependencies into Eclipse to delete the sub-projects from the library list in `Java Build Path` and add the projects as regular Eclipse dependencies.

## Importing the Gradle Definition into Eclipse
Work in progress...