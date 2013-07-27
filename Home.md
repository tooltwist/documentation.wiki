# Welcome to the documentation wiki!
[The private Tooltwist wiki](https://github.com/tooltwist/private/wiki)  

## Standard Directories
ToolTwist has standard directory locations for documentation and testing.

Some of these directories are created automatically in the github repository when you create a new project, but others require setting up after a project repository has been cloned onto your machine. The following command can be used to check the directories exist, and create them as necessary:

    curl -s -S -L https://github.com/tooltwist/documentation/raw/master/create-standard-directories.sh | sh


Here's a quick description of the directories:

    documentation
       |
       +--> github-pages
       |    This is a special branch of your github repository. Any files created on this branch will get
       |    published as a website, to <username>.github.com/<repository>. Note that after the git push,
       |    it takes several minutes for Github to update the site.
       |
       +--> restapis
       |    Create files in the _posts directory with unique dates then run Publish.sh. The generated API
       |    documentation get copied to github-pages/restapi and published to <username>.github.com/<repositoryName>/restapi. 
       |
       +--> github-wiki
       |    The files in this directory are a copy of your wiki on the Github site. It is not generally
       |    a good idea to maintain the wiki from here - it's better to use the web interface, but you
       |    can add images here and push them back to github. (Adding images is not possible with the web
       |    interface).
    
    testing
       |
       +--> features
       |    This directory contains tests using cucumber - "features" explained using plain English.
       |       |
       |       +--> step_definitions
       |       |    These are test cases written in Nodejs, that implement the features.


## Designing Pages / Designer
[[Why the "Powered By Tooltwist" widget is important]]  


## Programming / Workbench
[[Container widgets]]  
[[Custom page widgets]]  
[[Creating a new Webdesign project]]  
[[Installing JSHint]]  
[[Project Documentation]]  
[[Mustache Widgets]] (v8.2)  


## Testing
[[Testing Overview]]  
[[Behaviour Driven Development (BDD)]]  
[[Unit and Performance testing with JUnit]]  
[[Browser testing using Selenium]]  
[[Unit testing using Mocha]]  
[[Performance testing using JMeter]]  
[[Infrastructure tests]]  


## Server setup
[[Installing a reverse proxy using Apache]]  
[[Installing GIT from source]]  
[[Partition, Format, Mount a AWS EBS store]]  
[[Automatic Deployment]]  

## Designer Configuration
[[Default Search Page]]  
[[Page Data Directory]]  
[[Use nowrap in grids and frames]]  
[[Add px in css for frames]]   
[[Promoting webdesigns through to production]]  
[[Bypassing the menu]]  

## Support
[[Release Notes]]    
[[Patches]]    

## Other
[[Proposed Steps for Creating a Widget]]  
[[Topics around Node.js]]  
[[Tools related to documenting REST, JSON and Javascript]]  
[[Keeping a Mac running nicely]]  
[[Character Encoding Issues]]  

## Maven
[[Adding a project to Maven Central]] (short version)    
[[Submitting a project to Maven Central]] (from XData project)  
[[Setting up a private remote Maven repository]]  

## Topics for v8.0
[[Displaying snippet tabs]]  
[[Shared Zones]] (from May 2013)  

## Topics for v8.1
[[Maven support]]  
[[Groovy support]]  
[[Mustache support]]  
[[Filemap and server startup]]  
[[Converting from log4j to logback]]  

## Topics for v8.2 (future)
[[Fast widget loading]]  



--