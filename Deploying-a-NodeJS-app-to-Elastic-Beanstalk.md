# Setting up a new EB Environment
Assuming you already have an AWS Account... first, go to the Elastic Beanstalk management console.

![2016-07-17_01-00-45](https://cloud.githubusercontent.com/assets/848697/16896043/3f10f306-4bba-11e6-90a9-b53b85fc27b0.png)

![2016-07-17_00-53-07](https://cloud.githubusercontent.com/assets/848697/16896013/6cee80b4-4bb9-11e6-8ad1-c3855eedb0a1.png)

Click on _New Application_ and proceed through the steps. A few things to note:

1. Choose "Web Server environment" - we'll be accessing it over port 80.
1. Start with the sample application, and change it once we confirm it is working.  
1. Start without a database, and add one if required later.  
1. For _Environment Type_ choose _Load balancing, auto scaling_, so we can use a `.ebextensions/loadbalancer-terminatehttps.config` file in our project to route external HTTP from port 80 to Node app at port 3000 (or some other port).  



## Installing the AWC CLI
From http://docs.aws.amazon.com/elasticbeanstalk/latest/dg/eb-cli3-install.html#eb-cli3-install-osx:

    $ brew install awsebcli

## Creating a zip file
Before deploying you need to create a zip file. Unfortunately the default zip operations on OSX place extra metadata files into the .zip file, and these cause problems for Elastic Beanstalk. To prevent this, use the following command to bundle your application (run in the project directory):

    zip -r -X ../myapp-2.zip .



## References

http://docs.aws.amazon.com/elasticbeanstalk/latest/dg/eb-cli3.html

