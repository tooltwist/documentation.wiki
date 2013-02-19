## Installation
In Eclipse, go to the _Eclipse MarketPlace_ and install the m2e-wtp feature.

#### One-time setup
    mvn -Declipse.workspace=<eclipse workspace directory> eclipse:add-maven-repo

See http://stackoverflow.com/questions/4859825/how-to-add-maven-managed-dependencies-library-in-build-path-eclipse

## Converting a Project

### Commit all changes
IMPORTANT: Make sure _all_ your changes are committed to git, or else they may be lost.

### Move the source to Maven's directory naming conventions
1. Right click on the project and select New -> Source Folder.
2. Enter "___src/main___" as the Folder Name, and check ___Update Exclusion Filters in other source folders to solve nesting___. Click OK.

3. On the command line, go to your project and move your source to the new directory.(You'll need to do this one file/directory at a time, because moving src/* will try to move the main directory into itself).

        $ git mv src/ttStd  src/main  
        $ git mv src/META-INF/ src/main  

1. Git should recognise the source files as renamed, rather than deleted and created. Check the git status to check.

        $ git status  
        # On branch 8.1-dev  
        # Changes to be committed:  
        #   (use "git reset HEAD <file>..." to unstage)  
        #  
        #	renamed:    src/META-INF/MANIFEST.MF -> src/main/META-INF/MANIFEST.MF  
        #	renamed:    src/ttStd/basic/PublicSecurityPluggin.java -> src/main/ttStd/basic/PublicSecurityPluggin.java  
        #	renamed:    src/ttStd/basic/UserSecurityPluggin.java -> src/main/ttStd/basic/UserSecurityPluggin.java  
        #	renamed:    src/ttStd/company_maint/CompanyMaintUIM.java -> src/main/ttStd/company_maint/CompanyMaintUIM.java  
        #	renamed:    src/ttStd/contact_maintenance/ContactMaintenanceUIM.java -> src/main/ttStd/contact_maintenance/ContactMaintenanceUIM.java  
        ...

4. Back in Eclipse, right click on the project and select _Properties -> Java Build Path -> Source_. Click on \<project name/src\> and press _Remove_. Press OK when you're finished.

5. Right click on the project again and select New -> Source Folder. Enter __src/test__ for the Folder Name and press Finish.

### Add Maven nature to the project
* Right click on project -> Configure -> Convert to Maven Project.  If the "Create new POM" dialog is displayed, enter the customer's URL (e.g. com.tooltwist) for the group ID. Version will be based upon your project (e.g. 0.0.1-SNAPSHOT).

### Updating Project Dependencies
1. In the project properties, go to _Java Build Path_ -> _Projects_. Take note of the referenced projects, and then remove any that are already available via Maven. This includes tooltwist, ttStd, ttWbd, XData, and any projects you've already converted. Press OK when you've finished.

1. Open ___pom.xml___, and select the dependencies tab. Add each of the project dependencies you deleted to this screen. The _Select Dependency_ dialog is easy to use if you use the auto-complete feature - press Control-Space to get a list of allowable values. For tooltwist, ttStd and ttWbd, the Group Id is _com.tooltwist_.

1. From the top menu, select _Project -> Clean..._, select your project and press OK. Your project should now build cleanly.



--