Artifactory is installed as user _artifactory_ on the ToolTwist server, which runs on an AWS server in Singapore.

    # ssh artifactory@46.137.244.72 -p 2023

### Java
Artifactory requires Java 1.7+.

OpenJDK was already installed, but is 1.6, so I decided to install Oracle JDK8, which I installed following the instructions [here](https://gist.github.com/tankchintan/1335220) using `jdk-8u5-linux-x64.rpm` downloaded from [here](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html). I had to download from the Oracle site using my browser, in order to accept the license, then uploaded to the AWS server.

    (on my desktop)
    # scp -P 2023 jdk-8u5-linux-x64.rpm ec2-user@46.137.244.72:/tmp


    (log on to server)
    # ssh ec2-user@46.137.244.72 -p 2023
    # yum update
    # sudo rpm -i jdk-8u5-linux-x64.rpm
    # java -version
    java version "1.8.0_05"
    Java(TM) SE Runtime Environment (build 1.8.0_05-b13)
    Java HotSpot(TM) 64-Bit Server VM (build 25.5-b02, mixed mode)

#### Installing Artifactory
Installation involves simply downloading a zip file from the Artifactory site and unzipping it.

#### Running

    # ssh artifactory@46.137.244.72 -p 2023
    # cd ~/artifactory/bin
    # ./artifactory.sh


