# New Instructions
## Setting up with Amazon Cloud Formation
#### Step 1 - Create the S3 bucket for the Cluster

1. Go to the [Cloudformation page](https://ap-southeast-1.console.aws.amazon.com/cloudformation/home?region=ap-southeast-1#/stacks?filter=active>) and create a new bucket using template `ttcf-1-create-s3-bucket`. For the stack name, use *clustername-1*. Skip over the 2nd page (Options).

  This will create a bucket named something like `ttcf-a9-configs`. You can check the cluster has been created on the [S3 Buckets page](https://console.aws.amazon.com/s3/home?region=ap-southeast-1#).

  The _Resources_ tab on the stack's page shows what was created during the stack creation.

2. Create /Development/Cluster/*clusterName*, copying from another cluster.

3. Edit SETENV to set the parameters, _carefully_, then load the ecs.config file into the S3 bucket.

        ./sync-ecs.config

  Sometimes this gives a long error message "An unexpected error has occurred.... etc". This is usually a network related error and resolves if you try a few times.


#### Step 2 - Create the Cluster

1. Run CloudFormation script `ttcf-2-cluster`. For the stack name, use *clustername-2*.

2. Check that the cluster was created on the [ECS Clusters page](https://ap-southeast-1.console.aws.amazon.com/ecs/home?region=ap-southeast-1#/clusters).

#### Step 3 - Add an EC2 instance to the Cluster

_Note: This won't be needed if the previous step has been updated to create an initial instance._

1. Run CloudFormation script `ttcf-3-add-instance-to-cluster`.

        Stack name: *clustername-3*.
        EcsSecurityGroup: clustername-2-ecsSecurityGroup
        InstanceType: usually t2.medium or larger
        KeyName: choose an SSH key pair you have on your local machine (e.g. phil-singapore).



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
