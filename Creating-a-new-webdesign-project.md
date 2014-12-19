***Obsolete - see [[Web Project workflow - Creation through to Deployment]]***  


1) In the Tooltwist Workbench menubar, Select File -> New -> Folder and choose webdesign project. Specify the name of the folder and click Finish.  

![step1](https://raw.github.com/tooltwist/documentation/master/images/webdesign/step1.png)
***

2) Under your project folder you need to add the following directories.  
     - **navpoints**  
     - **widgets**  

_Figure below used the name "trackMotion" as the project name._  

![step2](https://raw.github.com/tooltwist/documentation/master/images/webdesign/step2.png)
***


3) Under the **widgets** folder, add the following directories.  
  _NOTE: the following names are mandatory. (* as your project name)_  

*_cutouts  
*_images  
*_pages  
*_zones  
     
![step3](https://raw.github.com/tooltwist/documentation/master/images/webdesign/step3.png)  
***

4) To load the directories in the designer, you need to provide a temp folder for the following:  

*_cutouts  
*_images  
*_pages  
*_zones 

add new a folder and enter the name as **temp/0.1**  

![step4](https://raw.github.com/tooltwist/documentation/master/images/webdesign/step4.png)
***

5) Right click the **widgets** folder and add a new file. Enter the name of the file as **project.xml**, with the following content.    

     <project>  
              <includeProject>tooltwist</includeProject>  
              <includeProject>ttStd</includeProject>  
              <includeProject>ttWbd</includeProject>  
              <includeProject>trackMotion_t</includeProject>  
    </project> 

![step5](https://raw.github.com/tooltwist/documentation/master/images/webdesign/step5.png)

_NOTE: * substitute the "trackMotion_t" to your tooltwist project name._
***

6) Right click again the **widgets** folder and add a new file. Enter the name of the file as **properties.xml**, with the following content.  

      <properties>  
	       <gitUserName>test</gitUserName>  
	       <gitPassword>test</gitPassword>  
 
	       <gitPromoteDirectory>/tooltwist/tooltwist_osx_8.0-beta/gitPromote/trackMotion</gitPromoteDirectory>  
	       <gitPromote>  
		      <label>Promote from test to Staging</label>  
		      <sourceBranch>development</sourceBranch>  
		      <destinationBranch>staging</destinationBranch>  
		      <backgroundColor>yellow</backgroundColor> 
	     </gitPromote>  
	      <gitPromote>  
		       <label>Promote from staging to Production</label>  
		       <sourceBranch>staging</sourceBranch>  
		       <destinationBranch>production</destinationBranch>  
		       <backgroundColor>red</backgroundColor>  
	      </gitPromote>  
      </properties>

![step6](https://raw.github.com/tooltwist/documentation/master/images/webdesign/step6.png)

_NOTE: * If you don't have a **gitPromote** folder, you need to create a new one an under this directory_:  

_/tooltwist/tooltwist_osx_8.0-beta/_ 

then create a new folder and specify the name of the project. This is used for specifying the value in              `<gitPromoteDirectory></gitPromoteDirectory>`    
***

7) Defining navpoints.   

  Right click the **navpoints** folder and add a new file. Enter the name of your project. example "trackMotion.xml". With the following initial content.  

	<navpoint>  
	  <id>trackMotion</id>  
	  <newId>0</newId>  
	  <type>group</type>  
	  <label>trackMotion</label>  
	  <url></url>  
	  <useSSL>N</useSSL>  
	  <notes>Various navpoints for trackMotion</notes>  
	  <onlyContainsAliases>N</onlyContainsAliases>  
	</navpoint>
	
![step7](https://raw.github.com/tooltwist/documentation/master/images/webdesign/step7.png)
***

8) This will be the hierarchy of the webdesign project.  

![step8](https://raw.github.com/tooltwist/documentation/master/images/webdesign/step8.png)