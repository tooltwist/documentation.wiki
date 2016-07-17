
The instructions here assume the Elastic Beanstalk environment for your application is already set up. To set up a new environment see [[Setting up Elastic Beanstalk]].

Before doing anything here it is probably best to have a look around the Amazon Elastic Beanstalk Dashboard, which is probably somewhere like https://ap-southeast-1.console.aws.amazon.com/elasticbeanstalk/home?region=ap-southeast-1.

![2016-07-17_01-00-45](https://cloud.githubusercontent.com/assets/848697/16896043/3f10f306-4bba-11e6-90a9-b53b85fc27b0.png)

In particular, become familiar with the concepts
- you can have multiple *applications*.  
- each application can have multiple *environments*.
- Environment names must be unique across all your applications.
- The name used in the **Environment Url** (e.g. http://mhp-test.ap-southeast-1.elasticbeanstalk.com) will be unique across all EB users in your region.
- **Application versions** are uploaded versions of the application, and can be deployed on any environment.


# Preparing your Application
A few files need to be added to tell EB how to deploy your application.

1. Check you have an up to date `package.json`.

1. Create `.elasticbeanstalk/config.yml` (update the application and environment names to those in the dashboard):

        branch-defaults:
          default:
            environment: mhp-test
            group_suffix: null
          master:
            environment: mhp-test
        global:
          application_name: mHealthPharma-api
          default_ec2_keyname: phil-singapore
          default_platform: Node.js
          default_region: ap-southeast-1
          profile: null
          sc: null

1. If your application has healthcheck URL other than just /, add a file named `.ebextensions/healthcheckurl.config`:

        option_settings:
          - namespace:  aws:elasticbeanstalk:application
            option_name:  Application Healthcheck URL
            value:  /echo/stuff


1. Elastic Beanstalk uses a reverse proxy named **nginx** to map port 80 externally to port 300 (or other) on your NodeJS server. Sometime it does not get the mapping right (this seems to be the case if your application opens multiple ports). If you have that problem, see [[Updating the Nginx config in Elastic Beanstalk]].

# Uploading the Application to Elastic Beanstalk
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

