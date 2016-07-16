


## Installing the AWC CLI
From http://docs.aws.amazon.com/elasticbeanstalk/latest/dg/eb-cli3-install.html#eb-cli3-install-osx:

    $ brew install awsebcli

## Creating a zip file
Before deploying you need to create a zip file. Unfortunately the default zip operations on OSX place extra metadata files into the .zip file, and these cause problems for Elastic Beanstalk. To prevent this, use the following command to bundle your application (run in the project directory):

    zip -r -X ../myapp-2.zip .



## References

http://docs.aws.amazon.com/elasticbeanstalk/latest/dg/eb-cli3.html

