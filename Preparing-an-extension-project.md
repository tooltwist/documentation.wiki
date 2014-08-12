Extension projects should be converted one at a time, in order of their dependencies. If A depends upon B, then B should be converted first.

If possible, make sure that the extension project compiles properly in Eclipse before starting.

Make sure you have all changes committed to git, and create a new branch for the conversion.

        $ git checkout -b v8.3-convert

#### Build.gradle
Create ___build.gradle___ in the root directory of you extension project.

[[Example build.gradle]]  

This file is almost identical for all extension projects. In mist cases only the dependencies need to be changed.

#### Gradle Wrapper
If the project does not already have `gradlew` and `gradlew.bat` scripts in it's root directory, create them with these commands and save them to git.

        $ gradle wrapper
        $ git add gradle gradlew gradlew.bat
        $ git commit -m "[CONFIG] Add Gradle wrapper"

#### Dependencies
In Eclipse take note of the 3rd party jars used by the project. We won't be using a 3rdPartyJars project or WEB-INF/lib from this point on. Rather these dependencies should be defined in build.gradle, and will be loaded back up into Eclipse.

It's a good idea to take a screen shot of the Build Path libraries in Eclipse, for later reference.

Update the dependencies section of build.gradle, then load the dependencies into Eclipse:

        $ gw eC eclipse              (gradlew eclipseClean eclipse)

In Eclipse:

1. refresh the project
1. In the project properties dialog, check the Source tab for dependencies, or overlap between src and src/main/java.
1. Remove any projects from the _Projects_ tab.
1. Check the Libraries tab contains a valid libraries for JRE System and Apache Tomcat.
1. Clean the project (Project->Clean).
1. If you have too many JSP errors, disable JSP Syntax Validation for the project. This can be done from the project Properties dialog, on the Validations pane. There was a bug here that caused Eclipse to hang. To prevent it, click on the _JSP Syntax Validator_ line first, before un-selecting the checkboxes.






---
#### Step 2 - Check the extension projects

1. Must NOT define a web.xml, but usually should define a **web-fragment.xml**.

  _src/META-INF/web-fragment.xml_:

        <?xml version="1.0" encoding="UTF-8"?>
        <web-fragment id="WebFragment_ID" version="3.0" xmlns="http://java.sun.com/xml/ns/javaee" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://java.sun.com/xml/ns/javaee http://java.sun.com/xml/ns/javaee/web-fragment_3_0.xsd">
        <display-name>skyportal</display-name>
                <name>skyportal</name>
        
                <servlet>
                        <servlet-name>tooltwist.skypepi.servlet.CourseNavigatorServlet</servlet-name>
                        <servlet-class>tooltwist.skypepi.servlet.CourseNavigatorServlet</servlet-class>
                </servlet>
                <servlet-mapping>
                        <servlet-name>tooltwist.skypepi.servlet.CourseNavigatorServlet</servlet-name>
                        <url-pattern>/servlet/tooltwist.skypepi.servlet.CourseNavigatorServlet</url-pattern>
                </servlet-mapping>
                ...
        
        </web-fragment>

  Your build.xml must contain this code to tell the JAR plugin to include the META-INF directory in the jar.

        sourceSets {
            main.compileClasspath += configurations.provided
            test.compileClasspath += configurations.provided
            test.runtimeClasspath += configurations.provided
            main {
                resources {
                    srcDir 'src'
                }
            }
        }

1. Check for interceptors that may stop the Designer from working.

  Check _config/interceptors/interceptor.*.xml_:

        <interceptor>
                <class>tooltwist.skypepi.interceptor.LoginInterceptor</class>
                <enabled>false</enabled>
        </interceptor>

ZZZZZ

#### Step 2 - Define Eclipse dependencies using build.gradle.

1. Create **build.gradle**

  [[Example build.gradle]]  

1. Define dependencies.

1. Upload dependencies to Eclipse.

        $ gradle eclipseClean

1. Check the _Java Build Path_ in Eclipse.

1. Update _Deployment Assembly_ in Eclipse.



#### Step 3 - Building from the command line with Gradle.
1. Create a gradle wrapper:

  _Gradle Wrapper_ is a set of scripts that simplify sharing Gradle build scripts across machines. When you ask Gradle to create the wrapper it creates `gradlew` for Unix and `gradlew.bat` for windows. When you run a standard gradle build command using the wrapper script instead of the normal gradle command (e.g. `./gradlew compile`), the script checks that the required version of Gradle is installed and downloads it if required.

  To create the wrapper, first add the following to build.gradle:

        task wrapper(type: Wrapper) {  
          gradleVersion = '1.12'  
        }  

  You then create the wrapper files with this command:

        $ gradle wrapper  
        ...
        $ ls -l
        total 120
        ...
        -rw-r--r--   1 ryandcangcoii  staff  8590  8 Aug 02:32 build.gradle
        ...
        -rwxr-xr-x   1 ryandcangcoii  staff  5080  7 Aug 20:12 gradlew
        -rw-r--r--   1 ryandcangcoii  staff  2404  7 Aug 20:12 gradlew.bat
        ...

  You can then build using the wrapper:

        ./gradlew jar

1. Create either **./init.gradle** or **~/.gradle/init.gradle**:

        gradle.projectsLoaded {
            rootProject.allprojects {
                buildscript {
                    repositories {
        			maven{
        			//url "http://repo.jfrog.org/artifactory/gradle"
        			url "http://repo.tooltwist.com/artifactory/tooltwist-all-in-one"
        			}
        		    dependencies {
        			classpath(group: 'org.jfrog.buildinfo', name: 'build-info-extractor-gradle', version: '2.0.12')
        		    }
        		}
                 }       
            }
        }

1. Create **~/.gradle/gradle.properties**:

        # Credentials to resolve ToolTwist artifacts
        TOOLTWIST_ARTIFACTORY_CONTEXTURL=http\://repo.tooltwist.com/artifactory/
        TOOLTWIST_ARTIFACTORY_REPO=tooltwist-all-in-one
        TOOLTWIST_ARTIFACTORY_USER=deployer
        TOOLTWIST_ARTIFACTORY_PASSWORD={DESede}xxxxxxxxxxxxxxxxx==
        
        # PRIVATE PRIVATE PRIVATE PRIVATE PRIVATE PRIVATE
        # Credentials to publish Myproject artifacts
        #
        #    WARNING!!! Do not share these around!!!!
        #   
        MYPROJECT_PUBLISH_ARTIFACTORY_CONTEXTURL=http\://repo.tooltwist.com/artifactory/
        MYPROJECT_PUBLISH_SNAPSHOT_REPO=myProject-snapshot-local
        MYPROJECT_PUBLISH_RELEASE_REPO=myProject-release-local
        MYPROJECT_PUBLISH_ARTIFACTORY_USER=myProject
        MYPROJECT_PUBLISH_ARTIFACTORY_PASSWORD={DESede}xxxxxxxxxxxxxxxxx==
        # PRIVATE PRIVATE PRIVATE PRIVATE PRIVATE PRIVATE


1. Switch from jog4j to **slf4j**

  The best way to do this is to change the build.gradle, import into Eclipse, and then rectify the compile errors from the Logger class is no longer being defined.

        [remove to build.gradle]
        compile group: 'log4j', name: 'log4j', version: '1.2.15'
        compile group: 'wsdl4j', name: 'wsdl4j', version: '1.6.3'

        [add to build.gradle]
        compile group: 'ch.qos.logback', name: 'logback-core', version: '0.9.30'
        compile group: 'ch.qos.logback', name: 'logback-classic', version: '0.9.30'
        compile group: 'org.slf4j', name: 'slf4j-api', version: '1.6.2'

  Import the dependencies into Eclipse (without log4j):

        $ gradlew eclipse

  Update your source files in Eclipse, based upon the compile errors shown in the _Problems_ tab. If you know your Eclipse short cuts this doesn't take long.

        [in your source files]
        import org.slf4j.Logger;
        import org.slf4j.LoggerFactory;
        ...
        private static final Logger logger = LoggerFactory.getLogger(MyThing.class);

#### Step 4 - Pushing to repo.tooltwist.com.

#### Step 5 - Running in standalone designer.

#### Step 6 - Deploying with standalone controller (skip this for now).

#### Step 7 - Deploying with full Controller.