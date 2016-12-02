# Setting up with Amazon Cloud Formation
In the following instructions, we'll create a cluster named _myCluster_ and a task named _myTask_. As you follow these instructions, replace these names with a real cluster name and the project name used in the configs repo.

### Step 1 - Create the ECS Cluster and it's S3 Bucket

1. Go to the [Cloudformation page](https://ap-southeast-1.console.aws.amazon.com/cloudformation/home?region=ap-southeast-1#/stacks?filter=active>) and create a new bucket using template  

  `https://s3-ap-southeast-1.amazonaws.com/ttcf-templates/ttcf-1-create-cluster`

  For the stack name, use *myCluster-1*. Skip over the 2nd page (Options).

1. Once the stack has been created, you can use the links on the _Outputs_ section to check that the cluster and S3 bucket have been created.

1. Copy the text from the _Outputs_ tab, which you will save in the next step. 

### Step 2 - Add an initial cluster config to the S3 Bucket

1. Create `/Development/Cluster/myCluster`, copying from another cluster. At this stage you need the top directory, but not the task directories within it.

1. Save the Outputs copied in the previous section into a file named 'stack-outputs.tab'.   


        $ cat >> stack-outputs.tab
        ClusterURL	https://ap-southeast-1.console.aws.amazon.com/ecs/home?region=ap-southeast-1#/clusters/xxx/containerInstances	ECS Cluster URL
        S3Bucket	ttcf-xxx-configs	S3 bucket
        Cluster	xxx	ECS Cluster
        S3BucketURL	https://console.aws.amazon.com/s3/home?region=ap-southeast-1#&bucket=ttcf-xxx-configs	S3 bucket URL
        (press <Ctrl-D> to finish)

2. Edit SETENV and set the parameters carefully. ***Make sure you update the S3 bucket's name.***

3. Load the ecs.config file into the S3 bucket:

        ./sync-ecs.config

  Sometimes this gives a long error message "An unexpected error has occurred.... etc". This is usually a network related error and resolves if you try a few times.


### Step 3 - Add an EC2 instance to the Cluster

1. Run CloudFormation script  

  `https://s3-ap-southeast-1.amazonaws.com/ttcf-templates/ttcf-3-add-instance-to-cluster`.

        Stack name: clustername-3.
        EcsSecurityGroup: clustername-2-ecsSecurityGroup
        InstanceType: usually t2.medium or larger
        KeyName: choose an SSH key pair you have on your local machine (e.g. phil-singapore).

2. Append the outputs section to `stack-outputs.tab`, but type in a newline and "INSTANCE" by hand to separate the sections.

        $ cat >> stack-outputs.tab 
        
        INSTANCE
        ecsSecurityGroupUrl	https://ap-southeast-1.console.aws.amazon.com/ec2/v2/home?region=ap-southeast-        1#SecurityGroups:search=xxx-1-ecsSecurityGroup-15CCB1YYQQ43C;sort=groupId	Instance Security Group URL
        ecsSecurityGroup	xxx-1-ecsSecurityGroup-15CCB1YYQQ43C	Instance Security Group
        instance	i-2d46aeac	EC2 Instance
        ipaddr	52.221.224.173	Instance IP Address
        instanceUrl	https://ap-southeast-1.console.aws.amazon.com/ec2/v2/home?region=ap-southeast-1#Instances:search=i-2d46aeac;sort=instanceId	Instance Security Group URL
        (press <Ctrl-D> to finish)


### Step 4 - Temporary login to the instance

***IMPORTANT***
The ability to log directly into the server is only a temporary measure, while you confirm the set up. Despite the security provided by RSA encryption and authentication, we must consider SSH to be a weak point for hackers. Please follow the following rules, under punishment of death!

  a) Only ever have one IP address whitelisted. If one is already there, you should overwrite it.  

  b) ___Remove this entry when you are finished, within the same day.___


To add temporary access:

1. Click on the _ecsSecurityGroupUrl_ link in the outputs of the previous step.

1. On the _Inbound_ tab, press edit. Add a temporary rule for SSH with the source as "My IP".

1. You should now be able to log into the EC2 instance from your command line, with a command like this:

        ssh -i ~/.ssh/phil-singapore.pem ec2-user@1.2.3.4

1. Verify that the S3 bucket has been mounted correctly:

        $ ls -l /CONFIGS_S3_BUCKET/ /Scripts/ /Volumes/
        /CONFIGS_S3_BUCKET:
        total 1
        ---------- 1 root root 182 Nov  4 03:33 ecs.config
        
        /Scripts/:
        total 0
        
        /Volumes/:
        total 0

1. Check that Docker and the ECS agent are running:

        $ docker ps
        CONTAINER ID        IMAGE                            COMMAND             CREATED             STATUS              PORTS               NAMES
        b733865597db        amazon/amazon-ecs-agent:latest   "/agent"            22 minutes ago      Up 22 minutes                           ecs-agent

### Step 5 - Add a task to the ECS cluster

1. Run CloudFormation script `https://s3-ap-southeast-1.amazonaws.com/ttcf-templates/ttcf-5-add-task-to-cluster`.  

        Stack name: clustername-5  
        dbAccessLocation: ignore this  
        ecsSecurityGroup: clustername-1-ecsSecurityGroup-xxxx  
        NeedCache, NeedDB: up to you...  
        TaskName: the name of the project, as stored in configs.tooltwist.com (eg. drinkcircle)  

1. This will create the database and REDIS cache as required. It will also create the Application Load Balancer (ALB) and log files from the tasks's Docker containers will be forwarded to [CloudWatch](https://ap-southeast-1.console.aws.amazon.com/cloudwatch/home?region=ap-southeast-1#logs:).

1. Append the outputs section for this stack to `stack-outputs.tab`, but type in a newline and "TASK" by hand to separate the sections.

        $ cat >> stack-outputs.tab 
        
        TASK
        dbPort	3306	Database host
        appDomain	ttcf-xxx-alb-crowdhound-1063185692.ap-southeast-1.elb.amazonaws.com	Application endpoint
        cacheHost	ttcf-xxx-crowdhound.i07nfr.0001.apse1.cache.amazonaws.com	Cache host
        logGroup	ttcf-xxx-ecs-crowdhound	Log group
        dbHost	ttcf-xxx-crowdhound.clcuugpfmr3s.ap-southeast-1.rds.amazonaws.com	Database host
        cachePort	6379	Cache host
        (press <Ctrl-D> to finish)



### Step 7 - Load the task definitions and configs

1. For each application, on your local machine prepare /Development/Cluster/_clustername_/_taskname_:

    i) sync the Scripts and Volumes to the S3 bucket.  
    ii) register the task with ECS.

  These can be done by running the numbered scripts.


### Step 8 - Initialize the database, etc
Database initialisation is performed from the EC2 instance, using scripts you edit in the cluster/task config directory (ie. in /Development/Cluster/_clustername_/_taskname_).

This directory can contain various useful scripts, for example for

- to run a healthcheck from the command line
- to initialise the database schema
- to load the database
- to access the REDIS cache
- to load the search engine

The exact scripts required will depend upon your application - you will need to create and update them to suit your needs. Each time you make changes, sync them to the S3 bucket and wait a few minutes for them to propagate through to the EC2 instance(s).

Bear in mind that the EC2 instance is unlikely to have client software installed to communicate with the database or REDIS. The easiest approach is to use a temporary docker container to configure and load these back ends - the official _mysql_ and _redis_ images from Docker hub work just fine. See the default scripts for an example.

The following are example commands used to initialise the database and search engine.

    $ ssh -i ~/.ssh/phil-singapore.pem ec2-user@1.2.3.4  
    Last login: Mon Nov  7 23:32:26 2016 from ppp121-44-67-215.xxxxx.xxxx.internode.on.net  
    ...  
    
    [ec2-user@ip-172-31-1-118 ~]$ sudo su  
    [root@ip-172-31-1-118 ec2-user]# cd /Scripts/crowdhound/  
    [root@ip-172-31-1-118 crowdhound]# bash db-init
    CMD=docker run -i --rm mysql mysql -h ttcf-xxx-crowdhound.clcuugpfmr3s.ap-southeast-1.rds.amazonaws.com -u root -pM0use123  
    ...  
      
    [root@ip-172-31-1-118 crowdhound]# bash db-load  
    CMD=docker run -i --rm mysql mysql -h ttcf-xxx-crowdhound.clcuugpfmr3s.ap-southeast-1.rds.amazonaws.com -u < Dump20161102.sql
    ...  
    


### Step 6 - CloudSearch
If your application uses SOLR for searching, you will need to use [CloudSearch](https://aws.amazon.com/cloudsearch/) in the ECS environment. Using a Docker container for SOLR won't work, because when the application starts the SOLR core will not be initialised, the healthcheck will fail, and the container will be killed and restarted, fail again, restart again, etc.

Cloudsearch provides a fully managed and backed-up service. CloudSearch can be set up manually from the [Cloudsearch Dashboard](https://ap-southeast-1.console.aws.amazon.com/cloudsearch/home?region=ap-southeast-1). Use the domain name ecs-_clustername_-_taskname_. Creating the domain takes a while.

The best way to define the fields to be indexed is to create a small JSON file containing an example document record.

Note that the source required to use Cloudsearch is similar to, but different, to the SOLR API. The _crowdhound_ project can provide an example of how documents can be loaded, updated and searched. For details of the API see [here](http://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/CloudSearchDomain.html#search-property).


### Step 9 - Starting the application

The first time, it is probably best to start the application progressively, as there are a lot of moving parts. If you try to start everything straight away you will probably get a load balancer health check that fails, with little information about what is actually wrong. Using a series of health checks, you can check that each piece is working correctly before you add more complexity to the picture.

![ecs-healthchecks](https://cloud.githubusercontent.com/assets/848697/20820852/64520520-b879-11e6-9760-731584103b13.png)

Initially start the application as an ECS Task using the [ECS Dashboard](https://ap-southeast-1.console.aws.amazon.com/ecs/home?region=ap-southeast-1#/clusters), and run health checks hc1 and hc2. Once these pass, shut down the task and start the application as an ECS service.

#### hc1 - health check from within the EC2 instance  
This checks that the application is working correctly within it's Docker container. Here's the typical steps:

    $ ssh -i ~/.ssh/phil-singapore.pem ec2-user@1.2.3.4
    $ sudo su
    # cd /Scripts/crowdhound
    # bash hc1

If the output contains an error, go to the Cloudwatch application logs and solve the problem before proceeding.

#### hc2 - healthcheck from outside (optional)  
This check can be run from your local machine's command line, or from your browser. First however, you will need to modify the ecsSecurityGroup for your cluster to allow access from the outside, to your docker container's port.

![2016-12-02_10-37-18](https://cloud.githubusercontent.com/assets/848697/20821391/0c3a8a0c-b87d-11e6-98a6-e0a8630dd723.png)

You should then be able to access the healthcheck from your browser using the internal Docker port number and the EC2 instance's IP address, with a URL similar to `http://1.2.3.4:12345/api/healthcheck`. You can similarly call it from the command line:

    $ curl -v http://1.2.3.4:12345/api/healthcheck


***Important: remove the open port from the security group as soon as you are finished.***

#### hc3 - the ALB's healthcheck  
This is the healthcheck performed by the Application Load Balancer. Go to the _Target Group_ page for your cluster/task and check the status.

![2016-12-02_10-47-35](https://cloud.githubusercontent.com/assets/848697/20821376/f4d54712-b87c-11e6-8852-c159134fa963.png)

If the `hc1` health check passed but the target group cannot call the same health check, then either it is checking the wrong endpoint (check the _Healthcheck_ tab), or else the security groups configuration is preventing the ALB from communicating with the EC2 instance. Check the configuration of the ecsSecurityGroup for your cluster allows access from the albSecurityGroup for the cluster/task. For example:

![2016-12-02_10-37-37](https://cloud.githubusercontent.com/assets/848697/20821392/0ef7a4be-b87d-11e6-8364-a47ec81f673d.png)

#### hc4 - external application healthcheck  
This involves running the healthcheck through the standard application endpoint, through the load balancer, on it's normal port (i.e. 80 or 443). For example, `ttcf-xxx-alb-crowdhound-1063185692.ap-southeast-1.elb.amazonaws.com/api/healthcheck`. If this healthcheck passes, then you application is available to the outside world.





1. On the [ECS Dashboard](https://ap-southeast-1.console.aws.amazon.com/ecs/home?region=ap-southeast-1#/clusters) select your cluster. On the `Tasks` tab press _Run New Task_ and select the previously uploaded task and run it with one instance.

2. (optional) Go to the security group for the instance and whitelist your IP address to the port used by the application on the instance (the host port used in the Docker mapping, such as 62322 for crowdhound). You should then be able to access the application from your browser, using the instance's IP address and that port.

  For example: http://54.251.181.13:62322/api/healthcheck

The exact url will depend upon your application.


### Step 10 - Add the Application Load Balancer (ALB)

1. Run CloudFormation script `https://s3-ap-southeast-1.amazonaws.com/ttcf-templates/ttcf-10-add-alb-for-task`.  

2. Go to the [Security Group page](https://ap-southeast-1.console.aws.amazon.com/ec2/v2/home?region=ap-southeast-1#SecurityGroups:sort=groupId) and enter the cluster id in the search field. You should then see three security groups, for database, ECS and the load balancer. Take the ID from the database security group (e.g. a7-4-ALBSecurityGroup-VCPFF9Q43AE2) and add it as an input to the ECS group for ports 0-65000.


### Step 11 - Start the application _as a service_

1. Stop the previous task

2. Start the task as a service

### Step 11 - Save the config information

1. Got to https://drive.google.com/drive/u/0/folders/0ByzEB7u5S7PbNVBjODh6MkFMdDg?ths=true and copy the `Cluster xxx` spreadsheet to a file matching your cluster's name and open the spreadsheet.

2. Select _File->Import_ and upload stack-outputs.tab with the "Replace current sheet" option.

3. Share this spreadsheet as required so developers can use the ECS Configuration for their task.

### Step 12 - Clean Up

*** Super Important ***  
Remove all inbound rules from the ECS Security Group that allow access from the outside.


## Gotchas

1. If the healthcheck requires a container to be initialized in order to return 200, it can run into a restart loop. When the healthcheck fails a few times, the service is shut down then restarted. If you can't get the container initialized fast enough the container will be repeatedly shut down.

  For example, when SOLR is run as a Docker container a "core" usually needs to be defined or the healthcheck will fail.

  If this is happening, you will see the status of the instances on the _Target Groups_ toggling between `initialize` and `draining`. The short-term solution is to increase the interval and number of retries for the healthcheck.

  In general, the solution must be to use containers that do not need to be loaded after restart, as Amazon may restart a container or service at any time.

2. When debugging, work from the inside out:  

  - On the EC2 instance, run

        **/Script/_clustername_/healthcheck**

  - In the ECS Security Group, open the port for the Docker container from your IP address, and call the container directly from your browser, using the IP address of the instance. For example:

        http://1.2.3.4:32322/api/healthcare

  - Test the app through the load balancer, using the domain name of the ALB, and port 80. For example:

        http://ttcf-a5-crowdhound.clcuugpfmr3s.ap-southeast-1.rds.amazonaws.com/api/healthcare

  The first two steps can be performed with the task running as a task. The last requires a service.



# Old Instructions
### First Time

[[ECS First-time setup]]  


### Creating a new Cluster

Step 1 - [[Using S3 for configuration and Docker volumes]]  

Step 2 - [[Create a new Cluster]]

Step 3 - [[Setting up a new instance]]  

Step 4 - [[Testing a new Cluster / Instance]]  


### Defining Tasks and Services

[[Defining an ECS task]]  

[[Setting up an ELB for ECS]]  

### Debugging  
<http://docs.aws.amazon.com/AmazonECS/latest/developerguide/troubleshooting.html>  

[[Removing unused Docker containers and images]]  

[[ECS problems - ulimits]]  

### Older stuff

[[Phil's ECS Notes]]  

### Other Notes
[[Amazon CLI for ECS Notes]]  
[[Extra Account setup steps]]  
[[ECS setup with Cloudformation]]  
[[Centralising logs with Cloudwatch]]  
