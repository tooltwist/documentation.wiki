### Introduction
    Automatic deployment allows the users to schedule automatic deployment to remote servers(e.g. SIT, UAT, Production). It can be a full deployment(jars and jsp) or just CMS deployment(jsp only).
    Full deployment can be used in testing(e.g. SIT) environment to get rid of "deployment after deployment" process as developers commits from time to time as they finished tasks within the sprint. On the other hand, CMS deployment is usually setup in Production environment to allow the clients to automatically rollout any adhoc CMS changes.

### Pre-requisite
   * Tooltwist Controller has been setup with the corresponding launchpad for deployment.
   * Tooltwist Designer has been setup.
   * Remote server(SIT, UAT, Production) has been setup.

### How to Setup Auto-deployment
   * From the Tooltwist Controller
      1. Select the specific Launchpad where to setup the auto-deployment.
      2. Click "View Build Log" from the sub-menu.
      3. Click <launchpad name> from the Jenkins tab.
      4. Select "Configure" from the drop-down menu list.
      5. Tick "Build periodically" check box.
      6. Set the schedule of auto-deployment.
      7. Apply & save changes.
      


