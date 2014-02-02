#### Problem Missing config files
In version 8.3 the config files need to get extracted from the ToolTwist jar files, unless you are building from source. If the config files are not extracted, an error will occur in the Designer.
 
        Servlet.service() for servlet jsp threw exception
          com.dinaa.ui.UiModuleException: com.dinaa.ui.UiConfigException: Fatal Error: no UI configuration files found
          at com.dinaa.ui.internal.UiConfigInternal.getModuleType(UiConfigInternal.java:141)
          at com.dinaa.ui.UiModule.getAlternateUrl(UiModule.java:1265)
          ...

The config files, and also widget files should be found within at the extension-project directories:

        $ ls -l extension-projects/*/
        extension-projects/tooltwist/:
        total 0
        drwxr-xr-x  3 philipcallender  wheel  102  2 Feb 16:08 config
        drwxr-xr-x  3 philipcallender  wheel  102  2 Feb 16:08 widgets
        
        extension-projects/ttStd/:
        total 0
        drwxr-xr-x  13 philipcallender  wheel  442  2 Feb 16:08 config
        
        extension-projects/ttWbd/:
        total 0
        drwxr-xr-x  10 philipcallender  wheel  340  2 Feb 16:08 config
        drwxr-xr-x  10 philipcallender  wheel  340  2 Feb 16:08 widgets

Extraction is normally done within the _build.gradle_ file for _ttsvr_, by a task named _extractConfigFromJars_. This task will not be able to identify the jar files from which to extract if the version of tooltwist jars specified in build.gradle does not match the versions specified in the package.json for the webdesign project.




