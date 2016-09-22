# Introduction

Amazon ECS uses one or more Amazon EC2 instances (servers) to run the Docker containers of our applications.

Many of the Docker containers require configuration information to be provided via _Volumes_, which we maintain in our repo configs.tooltwist.com.

Docker running on these EC2 instances also needs to know the credentials to access Dockerhub, so our Docker images can be pulled down from our private ToolTwist Dockerhub repo.

We allow all the EC2 instances in our cluster have the same config files for volumes, and the same credentials for Dockerhub, we use an S3 bucket to contain the config files, and mount the S3 bucket of each of the instances at the time it boots.

We can also update the S3 bucket from a local machine using a command named ___s3cmd___, and have those changes appear on all the instances in the cluster.


# Prepare the S3 bucket

### 1. Update your machine
Check that you have all the production configs required pulled from http://configs.tooltwist.com into `~/Configs-prod/<projectname>`.

### 2. Create an S3 bucket
Create an S3 bucket named *ecs-\<projectname\>-\<mode\>*, where mode is one of **dev**, **sit**, **stage**, or **prod**.

https://ap-southeast-1.console.aws.amazon.com/console/home?region=ap-southeast-1#

![2016-09-22_13-33-04](https://cloud.githubusercontent.com/assets/848697/18737924/67a4c600-80c9-11e6-833e-1aae4325ec8a.png)


### 3. Install s3cmd

We use a utility named __s3cmd__ to sync a local folder with the remote S3 bucket.

If it is not already installed on your local machine, install s3cmd with [these instructions](https://www.jacksoncage.se/posts/2013/04/08/Sync-files-to-S3-on-Mac-OS-X/).

### 4. Create a config directory for the cluster

    mkdir -p ~/Configs-prod/Cluster/<clustername>
    cd ~/Configs-prod/Cluster/<clustername>

### 4. Dockerhub credentials

Create an configuration file for ECS, named `ecs.config`. This file will be used to pass our Docker credentials to the ECS agent so it is able to download our private Dockerhub images.

    ECS_CLUSTER=<clustername>
    ECS_ENGINE_AUTH_TYPE=dockercfg
    ECS_ENGINE_AUTH_DATA={"https://index.docker.io/v1/":{"auth":"zq212MzEXAMPLE7o6T25Dk0i","email":"email@example.com"}}

You can get the strings above by using `docker login` to set your local credentials, then run `cat ~/.docker/config.json` to see a string similar to above. More details can be [found here](http://docs.aws.amazon.com/AmazonECS/latest/developerguide/private-auth.html), but don't use the format with username and password in the file.

Below we'll configure the EC2 instances to install this file from the S3 bucket, onto the instance, at the time the server starts. At this point however we are just creating the file, so we can sync it onto the S3 bucket.


### 5. Sync configs from your local machine

Create a script to sync using s3cmd in `sync.sh`. This should sync the ecs.config file, and also each of the production config directories for the projects that will be run in the cluster (but not other projects).


    #!/bin/bash
    #
    #	Synchronise configs to S3 bucket
    #
    BUCKET=s3://ecs-devel-b-configs
    
    # ECS Config
    s3cmd sync --delete-removed ecs.config ${BUCKET}/ecs.config
    
    # Project configs
    s3cmd sync --delete-removed ~/Configs-prod/drinkcircle/prod ${BUCKET}/Configs-prod/drinkcircle/prod/

Now run the script:

    $ chmod +x sync.sh
    $ ./sync.sh 
    WARNING: Module python-magic is not available. Guessing MIME types based on file extensions.
    'ecs.config' -> 's3://ecs-devel-b-configs/ecs.config'  [1 of 1]
     161 of 161   100% in    0s   457.46 B/s  done
    Done. Uploaded 161 bytes in 1.0 seconds, 161.00 B/s. Copied 0 files saving 0 bytes transfer.
    WARNING: Module python-magic is not available. Guessing MIME types based on file extensions.
    ...

Later, this script can be run every time any of the production configs are changed.



# Mounting the S3 bucket into new instances

### Allow the EC2 instances to access the S3 bucket

Open the Identity and Access Management (IAM) console at https://console.aws.amazon.com/iam/.

- In the navigation pane, choose Roles.

- Choose the IAM role you use for your container instances (this role is likely titled ecsInstanceRole). For more information, see Amazon ECS Container Instance IAM Role.

- Under Managed Policies, choose Attach Policy.

- On the Attach Policy page, type S3 into the Filter field to narrow the policy results.

- Check the box to the left of the AmazonS3ReadOnlyAccess or AmazonS3FullAccess policy and click Attach Policy.

### Mounting at Server startup

Now that we've placed all the files we require into our S3 bucket, we now need to use them in each of the EC2 instances in our cluster. At the time an EC2 instance starts a script referred to as ___User Data___ is run - we will use this to copy ecs.config into it's standard location on the instance, and to then mount the S3 bucket so it can be used to provide volumes for the Docker containers.

User Data is defined against each EC2 instance. You can define this when the instance is first defined, or you can modify an existing instance after you have stopped the instance.

![2016-09-22_00-44-46](https://cloud.githubusercontent.com/assets/848697/18720631/4bc74fee-805f-11e6-96f0-3c840fb743a4.png)

In some cases the instance cannot be stopped without being terminated (deleted). In this case a new instance will need to be created.

    #!/bin/bash
    
    # Install ECS config from S3 bucket
    yum install -y aws-cli
    aws s3 cp s3://ecs-devel-b-configs/ecs.config /etc/ecs/ecs.config
    
    # Install s3fs
    if [ ! -e /usr/local/bin/s3fs ] ; then
        yum -y install automake fuse fuse-devel gcc-c++ git libcurl-devel libxml2-devel make openssl-devel
        git clone https://github.com/s3fs-fuse/s3fs-fuse.git
        cd s3fs-fuse
        ./autogen.sh
        ./configure
        make
        sudo make install
    fi

    # Mount the S3 bucket
    echo <MYIDENTITY>:<MYCREDENTIAL>  > /etc/passwd-s3fs
    chmod 600 /etc/passwd-s3fs
    mkdir -p /Configs-prod

    /usr/local/bin/s3fs <BUCKET_NAME> /Configs-prod
    
    # Create a marker file, so we know it ran
    date >> /tmp/user-data-was-run

    
    
Once the instance has started, the S3 bucket should be mounted at `/Configs-prod`.

# References

<http://docs.aws.amazon.com/AmazonECS/latest/developerguide/ecs-agent-config.html>

<http://docs.aws.amazon.com/AmazonECS/latest/developerguide/ecs-agent-config.html#ecs-config-s3>

<http://docs.aws.amazon.com/AmazonECS/latest/developerguide/launch_container_instance.html>

<https://www.jacksoncage.se/posts/2013/04/08/Sync-files-to-S3-on-Mac-OS-X/>

<https://github.com/s3fs-fuse/s3fs-fuse>

