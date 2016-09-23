We follow the instructions provided by Amazon.

<http://docs.aws.amazon.com/AmazonECS/latest/developerguide/launch_container_instance.html>  


***Except...***


In step 10, use the _User Data_ as described below.




## Defining 'User Data'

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

    /usr/local/bin/s3fs <BUCKET_NAME> /Configs
    
    # Create a marker file, so we know it ran
    date >> /tmp/user-data-was-run

    
Once the instance has started, the S3 bucket should be mounted at `/Configs`.





### Mounting at Server startup

Now that we've placed all the files we require into our S3 bucket, we now need to use them in each of the EC2 instances in our cluster. At the time an EC2 instance starts a script referred to as ___User Data___ is run - we will use this to copy ecs.config into it's standard location on the instance, and to then mount the S3 bucket so it can be used to provide volumes for the Docker containers.

User Data is defined against each EC2 instance. You normally specify the user data when the instance is first defined.



# Defining User Data fro an existing instance

This may, or may not be possible - an instance must be stopped in order to re-define the user data, and some instances are set up so that they are terminated (deleted) as soon as the instance stops.

If it is possible in your configuration, this is where to do it...


![2016-09-22_00-44-46](https://cloud.githubusercontent.com/assets/848697/18720631/4bc74fee-805f-11e6-96f0-3c840fb743a4.png)



# References

<https://github.com/tooltwist/documentation/wiki/Setting-up-a-new-instance#defining-user-data>  

<http://docs.aws.amazon.com/AmazonECS/latest/developerguide/ecs-agent-config.html>

<http://docs.aws.amazon.com/AmazonECS/latest/developerguide/ecs-agent-config.html#ecs-config-s3>

<http://docs.aws.amazon.com/AmazonECS/latest/developerguide/launch_container_instance.html>

<https://www.jacksoncage.se/posts/2013/04/08/Sync-files-to-S3-on-Mac-OS-X/>

<https://github.com/s3fs-fuse/s3fs-fuse>

