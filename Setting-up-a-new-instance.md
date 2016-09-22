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

