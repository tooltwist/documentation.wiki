These steps need to be performed once for each Amazon AWS account...

Access the ECS Dashboard by selecting _EC2 Container Service_ on the AWS menu.

![2016-09-23_09-51-55](https://cloud.githubusercontent.com/assets/848697/18771721/b0156840-8173-11e6-99d9-d3b0f55cec3a.png)

***IMPORTANT NOTE***
If you see the ECS dashboard then the steps on this page are probably already run, and you can leave this page now.

![2016-09-23_09-52-38](https://cloud.githubusercontent.com/assets/848697/18771722/b3d92016-8173-11e6-9feb-295cf3ffd635.png)


### First time Wizard
The first time you go to the ECS Dashboard it will show you the [First Time Wizard](https://ap-southeast-1.console.aws.amazon.com/ecs/home?region=ap-southeast-1#/firstRun). Using this will create a cluster named `default` and it will also set up the security groups, subnets, and everything else required to run ECS.

![2016-09-23_09-50-29](https://cloud.githubusercontent.com/assets/848697/18771723/b8f28222-8173-11e6-9d40-9ac09743e394.png)

A few notes while using this wizard:
- Create the sample application, but not the registry.  
- Don't set up an ELB 1.


### Grant ECS access to S3 buckets

Open the Identity and Access Management (IAM) console at https://console.aws.amazon.com/iam/.

In the navigation pane, choose Roles.

Choose the IAM role you use for your container instances (this role is likely titled ecsInstanceRole). For more information, see Amazon ECS Container Instance IAM Role.

Under Managed Policies, choose Attach Policy.

On the Attach Policy page, type S3 into the Filter field to narrow the policy results.

Check the box to the left of the AmazonS3ReadOnlyAccess or AmazonS3FullAccess policy and click Attach Policy.
