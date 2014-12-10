## Introduction

At Twist Resources we use two artifactory servers.  

1. A cloud-based server - (http://repo-tooltwist.com). This server is publicly accessible so requires full authenticated access, and contains a separate 'local' repository for each of our projects/clients.  

2. A server in the office, that caches the repositories from the remote server to reduce network traffic and provide fast builds, at (http://officerepo.local:8081). This repository in behind our filewall so allows anonymous access. A single _virtual repository_ named `office-all-in-one` allows any user in our office to access the jars in any of our projects.

Note that we publish to the remote server, but normally resolve artifacts during our builds from the local server. 

See [here](https://github.com/tooltwist/documentation/wiki/Gradle-for-v8.4#configuring-for-our-artifactory-setup) for the Gradle configuration for this set up.


## Adding a new repository

Whenever we have a new project or client that need it's own repository, several steps are required to provide appropriate access.

#### Step 1 - Create the remote repository