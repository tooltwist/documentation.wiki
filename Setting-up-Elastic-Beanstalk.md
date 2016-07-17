These instructions show how to create a new Elastic Beanstalk application and/or environment. If you want to deploy to an existing environment see [[Deploying a NodeJS app to Elastic Beanstalk]].

Assuming you already have an AWS Account... first, go to the Elastic Beanstalk management console.

![2016-07-17_01-00-45](https://cloud.githubusercontent.com/assets/848697/16896043/3f10f306-4bba-11e6-90a9-b53b85fc27b0.png)

![2016-07-17_00-53-07](https://cloud.githubusercontent.com/assets/848697/16896013/6cee80b4-4bb9-11e6-8ad1-c3855eedb0a1.png)

Click on _New Application_ and proceed through the steps. A few things to note:

1. Choose "Web Server environment" - we'll be accessing it over port 80.
1. For _Environment Type_ choose _Single Server_.  
1. Ensure you specify a "Key Pair".
1. Start with the sample application; you can replace it with your application once the servers are running.  
1. Start without a database, and add one if required later.  


## Setting up Policies

You'll wish to specify policies that allow developers and testers to deploy to some specific environments, but to prevent them having full admin access to the EC2 account. This page has some example policy definitions.

http://docs.aws.amazon.com/elasticbeanstalk/latest/dg/ExamplePolicies_AEB.html
