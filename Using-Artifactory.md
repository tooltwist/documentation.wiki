Artifactory is an open source repository manager, that stores the JAR files used by Gradle or Maven.

Artifactory provides several roles:

- a repository where we can publish the jars of ToolTwist and our projects.
- a cache for jar files that can be placed on the local network, removing the need for everyone to download the same jars from slow remote repositories.
- to simplify build configurations by provide a single 'virtual' repository, that actually refers to multiple remote repositories.
- providing access to control, to limit access to the JARs of private projects.

Artifactory has an administration web interface.


#### Our configuration
ToolTwist jars can be accessed from http://repo.tooltwist.com/artifactory/tooltwist-all-in-one. This is a server hosted on AWS, external to the office.

To provide faster builds in the office, we will be setting up another Artifactory server within the office, which will cache the jars from the main repository above.

_Note: this isn't available yet (Phil 2014-06-01)_

#### Simplistic build script
In this simple build script, we want to build our project using jars stored in our Artifactory repository.

    apply plugin: 'java'
    apply plugin: 'maven'
                    
    group 'com.phil.stuff'
    version "1.0"
    
    dependencies {
            compile(group: 'commons-lang', name: 'commons-lang', version: '2.6')
            compile(group: 'org.apache.lucene', name: 'lucene-core', version: '2.2+')
            compile(group: 'com.phil.junk', name: 'a', version: '1.0')
            compile(group: 'com.tooltwist', name: 'xdata', version: '8.3+')
    }
    
    repositories {
            maven {
                    url "http://repo.tooltwist.com/artifactory/tooltwist-all-in-one"
            }
    }   

A few things to note:
- This single repository can be use to access ToolTwist jars and also most other jars. This is possible because it is a 'virtual' repository, and actually maps onto multiple external repositories.
- The repository is in _Maven_ format. We do not use the Ivy or Gradle formats available in Artifactory.
- This project does not publish anything to the repository.




#### Developer configuration

1. Install gradle on your machine.

1. Create ~/.gradle/gradle.properties

      artifactory_user=deployer
      artifactory_password={DESede}NHQy0vlg4pUDMRBUsJ96nA==
      artifactory_repo=http\://repo.tooltwist.com/artifactory

These are examples only. Ask the artifactory administrator for a user name. To get the encrypted password, log into artifactory and click on your name next to _Logged in as_. Enter your password and press the _Unlock_ button. You encrypted password will be displayed.

1. Copy the configuration of an existing gradle project. Note that the lines 

### Passwords, etc


#### Including the Artifactory plugin
Add the following to the top of your _build.gradle_.

    apply plugin: 'artifactory'

This plugin will need java classes to work, and these can be pulled down from the ToolTwist repo like this:

    buildscript {
        repositories {
            maven {
                url TOOLTWIST_ARTIFACTORY_CONTEXTURL + TOOLTWIST_ARTIFACTORY_REPO
                credentials {
                    username = "${TOOLTWIST_ARTIFACTORY_USER}"
                    password = "${TOOLTWIST_ARTIFACTORY_PASSWORD}"
                }
            }
            mavenCentral()
        }
        dependencies {
            classpath(group: 'org.jfrog.buildinfo', name: 'build-info-extractor-gradle', version: '2.0.9')
        }
}

#### Defining the repositories

    version = ...
    
    // Remember whether this is a snapshot or release,
    // so we publish it to the correct repository.
    project.ext.isSnapshot = version.endsWith("-SNAPSHOT")
    
    ...
    
    artifactory {
        publish {
            repository {
                contextUrl = "${TOOLTWIST_PUBLISH_ARTIFACTORY_CONTEXTURL}"
                repoKey = isSnapshot ? "${TOOLTWIST_PUBLISH_SNAPSHOT_REPO}" : "${TOOLTWIST_PUBLISH_RELEASE_REPO}"
                username = "${TOOLTWIST_PUBLISH_ARTIFACTORY_USER}"
                password = "${TOOLTWIST_PUBLISH_ARTIFACTORY_PASSWORD}"
                maven = true
                ivy {
                  ivyLayout = '[organization]/[module]/ivy-[revision].xml'
                  artifactLayout = '[organization]/[module]/[revision]/[module]-[revision](-[classifier]).[ext]'
                  mavenCompatible = true
                }
            }
            defaults {
                publishConfigs('archives', 'published')
                properties = ['build.status': "$it.project.status".toString()]
            }
        }
        resolve {
            repository {
                contextUrl = "${TOOLTWIST_ARTIFACTORY_CONTEXTURL}"
                repoKey = "${TOOLTWIST_ARTIFACTORY_REPO}"
                username = "${TOOLTWIST_ARTIFACTORY_USER}"
                password = "${TOOLTWIST_ARTIFACTORY_PASSWORD}"
                maven = true
            }
        }
    }


When code is being compiled, the _resolve_ section is used to find the dependencies. This will typically refer to a 'virtual' repository that Artifactory maps onto multiple remote repositories. An example is http://repo.tooltwist.com/artifactory/tooltwist-all-in-one.

Once the build is complete, jars and other artifacts can be loaded up to Artifactory to a repository defined in the _publish_ section.

If the version number is specified as a snapshot, such as _3.1-SNAPSHOT_, then the version number will be converted by Artifactory into a timestamp, such as _8.3.1-20140603.100833-1_. When a project provides a version number ending with "-SNAPSHOT" it will automatically pull down the latest snapshot version.

Snapshots are used in development, where the code is updating constantly and we need to build or test against the latest version. In all other cases, a release version should be used. ___Note that it is essential that snapshots are not used in production___. We place the snapshot and release versions of jar files in different repositories to prevent them getting confused.

The person looking after Artifactory can provide you with the names of the repositories for your project.

---