In v8.3 of ToolTwist, to Controller functionality has a major change.

Previously the Controller pulled source from git and compiled it from scratch using Ant scripts.

In v8.3 the Controller uses [Gradle](http://www.gradle.org/) to build and run the server, and then [Grunt](http://gruntjs.com/) to post-process the website files before transferring them to the remote server. This is all initiated using the `tooltwist` command line tool.

This is a transitional version, part old and part new, so the process flow is a little convoluted. However the  transition to a streamlined process is straightforward and will occur in the next version.

1. The entry point is now the `tooltwist` command line, which can be called directly from Hudson.

        tooltwist --controller <launchpad-name>

 This must be run in the launchpad directory `/ControllerV8/launchpads/<launchpad-name>`.

 This downloads a webdesign project from git as defined by the payloads mapped onto the launchpad (stored in deploymentConfig._launchpad_.xml). The difference now is that ___everything in the payload mapping is ignored___ except the webdesign project. The extension projects are determined by a file named `project.json` in top level of the webdesign project.

2. The `tooltwist` command checks that prerequisite software is installed, including Java, Gradle, ImageMagick, and Ruby.

3. Config files get created using Mustache templates. By default the templates in the directory `/usr/local/lib/node_modules/tooltwist/templates`. If you wish to override any of these templates, create a directory named `/ControllerV8/config_files/templates.<launchpad-name>` and place the modified template there, then run tooltwist with `--template-dir <template-directory>.

4 The `tooltwist` command starts Gradle to build the tomcat server using JAR files downloaded from Gradle and Maven repositories. , and trigger the code generation process.

5. Gradle calls `${TTC_CONFIG}/bin/launchpad-8.3.sh <launchpad-name> generate` to generate the website. This is a stripped down version of the previous lauchpad.sh script. This uses a Ruby script to start multiple threads, which use curl to call `http://localhost:<port>/ttsvr/generator`. This script divides the workload according to the launchpad configuration, and after asking the tomcat server for a list of navpoints using `http://localhost:<port>/ttsvr/listNavpoints`. It does this by creating _filter_ definitions in `/ControllerV8/launchpad/<launchpad-name>/filters`.

6. The `generator` servlet in the Tomcat server (still running within Gradle) runs the filter plugins defined in the filter files. This includes

  - installing WebContent files
  - widgets generating web assets
  - generating navpoints
  - converting URLS to a different webapp.

7. The `tooltwist` command calls _npm install_ and then _grunt_ to do file processing.
  - copies jar files to image directory

8. The `tooltwist` command calls `${TTC_CONFIG}/bin/launchpad-8.3.sh <launchpad-name> transfer` to install the files to the remote server using it's Ruby script ``. This script in turn calls `${TTC_CONFIG}/bin/installLaunchpad <launchpad-name>` which uses the Java utility `tooltwist.controller.util.InstallerUtil <launchpad-name>`. If an error occurs an email is sent.



