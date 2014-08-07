Phil 5th August 2014 - This page is work in progress.

1. Get the extension projects all working in Eclipse.

1. Create a build.gradle with dependencies, that still allows building in Eclipse.

1. Building from the command line with Gradle.
  - use gradlew

        task wrapper(type: Wrapper) {
          gradleVersion = '1.12'
        }

        $ gradle wrapper


  - need either **./init.gradle** or **~/.gradle/init.gradle**

        gradle.projectsLoaded {
            rootProject.allprojects {
                buildscript {
                    repositories {
        			maven{
        			//url "http://repo.jfrog.org/artifactory/gradle"
        			url "http://repo.tooltwist.com/artifactory/gradle"
        			}
        		    dependencies {
        			classpath(group: 'org.jfrog.buildinfo', name: 'build-info-extractor-gradle', version: '2.0.12')
        		    }
        		}
                 }       
            }
        }

  - need ~/.gradle/gradle.properties


  - Switch from jog4j to slf4j

        [remove]
        compile group: 'log4j', name: 'log4j', version: '1.2.15'
        compile group: 'wsdl4j', name: 'wsdl4j', version: '1.6.3'

        [add]
        compile group: 'ch.qos.logback', name: 'logback-core', version: '0.9.30'
        compile group: 'ch.qos.logback', name: 'logback-classic', version: '0.9.30'
        compile group: 'org.slf4j', name: 'slf4j-api', version: '1.6.2'


        import org.slf4j.Logger;
        import org.slf4j.LoggerFactory;
        ...
        private static final Logger logger = LoggerFactory.getLogger(BlogAdminBlogDetailsProductionHelper.class);

1. Pushing to repo.tooltwist.com.

1. Running in standalone designer.

1. Deploying with standalone controller (skip this for now).

1. Deploying with full Controller.