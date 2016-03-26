Back: [[How Docker helps staging and production]] <code>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</code> Next: [[CI for Webdesign projects]]  

A good description of **Continuous Integration** comes from ThoughtWorks:

> Continuous Integration (CI) is a development practice that requires developers to integrate code into a shared repository several times a day. Each check-in is then verified by an automated build, allowing teams to detect problems early.
>
> By integrating regularly, you can detect errors quickly, and locate them more easily.

https://www.thoughtworks.com/continuous-integration

In our case, we get an added advantage from CI because it looks after most of our publishing deployment issues for us. Combined with Docker we get huge savings - we simply save changes to our projects to Github, and they magically result in jar files being installed into Artifactory, and Docker images being published to Docker Hub.