### Introduction
    Automatic deployment allows the users to schedule automatic deployment to remote servers(e.g. SIT, UAT, Production). It can be a full deployment(jars and jsp) or just CMS deployment(jsp only).
    Full deployment can be used in testing(e.g. SIT) environment to get rid of "deployment after deployment" process as developers commits from time to time as they finished tasks within the sprint. On the other hand, CMS deployment is usually setup in Production environment to allow the clients to automatically rollout any adhoc CMS changes.

### Pre-requisite
   * Tooltwist Controller has been setup with the corresponding launchpad for deployment.
   * Tooltwist Designer has been setup.
   * Remote server(SIT, UAT, Production) has been setup.

### How to Setup Auto-deployment
   * From the Tooltwist Controller:
      1. Select the specific Launchpad where to setup the auto-deployment.
      2. Click "View Build Log" from the sub-menu.
      3. Click <launchpad name> from the Jenkins tab.
      4. Select "Configure" from the drop-down menu list.
      5. Tick "Build periodically" check box.
      6. Set the schedule of auto-deployment.
      7. Apply & save changes.

   * From the Remote Server:
      1. Create another 2 copy of ".fip-destination" from the "server" folder. Name them as ".fip-destination-manual" to be used for manual deployment & ".fip-destination-auto" for auto-deployment.

         $ cd server
         $ cp .fip-destination .fip-destination-manual
         $ cp .fip-destination .fip-destination-auto

      2. Edit ".fip-destination-auto" and replace the value of protected to "protect=mysql/.*,tomcat/work/.*,tomcat/logs/.*,tomcat/lib/.*,tomcat/endorsed/.*,tomcat/bin/.*,tomcat/conf/.*,tomcat/webapps/elbhc/.*,tomcat/webapps/ttsvr/WEB-INF/.*,protected/.*". This is to add protected folders and files you don't want to overrides during autodeployment.

      3. Override the ".fip-destination" with the ".fip-destination-auto"

         $ cp .fip-destination-auto .fip-destination

      4. Run the Fipserver on the background by appending " &" at the end of the usual command to run the Fipserver.
        
        $ cd ~/serverkit/fip/
        $ ./fipserver -v 39393 &


      NOTES: When doing the manual deployment, make sure to override the ".fip-destination" with the ".fip-destination-manual"  
        
       $ cd ~/server
       $ cp .fip-destination-auto .fip-destination

   * From the Tooltwist Designer:
       1. Make sure to approved any changes you want to be included on the auto-deployment.
       2. Don't forget to Sync with repository.


      


