# Setting up a new EB Environment
The instructions here assume the Elastic Beanstalk environment is already set up. To set up a new environment see [[Setting up Elastic Beanstalk]].
 
Assuming you already have an AWS Account... first, go to the Elastic Beanstalk management console.

![2016-07-17_01-00-45](https://cloud.githubusercontent.com/assets/848697/16896043/3f10f306-4bba-11e6-90a9-b53b85fc27b0.png)

![2016-07-17_00-53-07](https://cloud.githubusercontent.com/assets/848697/16896013/6cee80b4-4bb9-11e6-8ad1-c3855eedb0a1.png)

Click on _New Application_ and proceed through the steps. A few things to note:

1. Choose "Web Server environment" - we'll be accessing it over port 80.
1. For _Environment Type_ choose _Load balancing, auto scaling_, so we can route external HTTP from port 80 to our Node app at port 3000 (or some other port).  
1. Start with the sample application; you can replace it with your application once the servers are running.  
1. Start without a database, and add one if required later.  



# Preparing your Application
Not much is required for a NodeJS project.

1. Check you have an up to date `package.json`.

1. Create a file `.ebextensions/loadbalancer-terminatehttps.config` with the following contents:

        option_settings:  
          aws:elb:listener:80:  
            InstancePort: 3000  
            InstanceProtocol: HTTP  

# Uploading the Application
Zip up the contents of the project folder, excluding .git*, node_modules, and any other files that aren't part of the application. Do not include the folder itself (i.e. the zip file should contain ./package.json, not ./myapp/package.json). For OSX, note the section on zipping files below.

Once you have the zip file you can upload it to replace the running version of an application.

![2016-07-17_01-24-18](https://cloud.githubusercontent.com/assets/848697/16896124/67691074-4bbd-11e6-94c0-da58863282a4.png)

Once the Application has been upgraded you can jump directly to it's webpage by clicking on the URL shown on the dashboard.

![2016-07-17_01-27-34](https://cloud.githubusercontent.com/assets/848697/16896132/d777f9e8-4bbd-11e6-9f00-317d54e620f4.png)

# Debugging Problems
When a problem occurs you will usually only see limited information in the dashboard's _Recent Events_ section. To see the log output of your NodeJS application, click on the _Logs_ tab.


![2016-07-17_01-28-32](https://cloud.githubusercontent.com/assets/848697/16896133/ddc3c958-4bbd-11e6-8f8e-cb4c9ee78d75.png)




Try _Request Logs->Last 100 Lines_ first - in most cases it will contain what you need to see.

Keep in mind that there are two different types of errors:

1. The load balancer or it's Health Check configuration are incorrect, or
1. Your application is not working.

Clarifying the type of error first will save a lot of time.

# Other Topics
### Installing the AWC CLI
From http://docs.aws.amazon.com/elasticbeanstalk/latest/dg/eb-cli3-install.html#eb-cli3-install-osx:

    $ brew install awsebcli

### Creating a zip file
Before deploying you need to create a zip file. Unfortunately the default zip operations on OSX place extra metadata files into the .zip file, and these cause problems for Elastic Beanstalk. To prevent this, use the following command to bundle your application (run in the project directory):

    zip -r -X ~/Deskytop/myapp-2.zip .



## References

http://docs.aws.amazon.com/elasticbeanstalk/latest/dg/eb-cli3.html

