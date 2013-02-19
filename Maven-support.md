
### Installation
In Eclipse, go to the _Eclipse MarketPlace_ and install the m2e-wtp feature.

### One-time setup
    mvn -Declipse.workspace=<eclipse workspace directory> eclipse:add-maven-repo

See http://stackoverflow.com/questions/4859825/how-to-add-maven-managed-dependencies-library-in-build-path-eclipse

## For the Project

#### Commit all changes
IMPORTANT: Make sure _all_ your changes are committed to git, or else they may be lost.

#### Move the source to Maven's directory naming conventions
1. Right click on the project and select New -> Source Folder.
2. Enter "___src/main___" as the Folder Name, and check ___Update Exclusion Filters in other source folders to solve nesting___. Click OK.

3. On the command line, go to your project and move your source to the new directory.

    $ git mv src/ttStd  src/main
    $ git mv src/META-INF/ src/main

(You'll need to do this one file/directory at a time, because moving src/* will try to move the main directory into itself.)

4. Back in Eclipse, right click on the project and select Properties -> Java Build Path -> Source. Click on \project name/src\> and press _Remove_. Press OK.

5. Right click on the project again and select New -> Source Folder. Enter __src/test__ for the Folder Name and press Finish.

## Convert to be a Maven project
* Right click on project -> Configure -> Convert to Maven Project.  If the "Create new POM" dialog is displayed, enter the customer's URL (e.g. com.tooltwist) for the group ID. Version will be based upon your project (e.g. 0.0.1-SNAPSHOT).

## Update the POM File
Open ___pom.xml___, and select dependencies.
--