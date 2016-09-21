# Creating the S3 bucket

## 1. Create an S3 bucket

## 2. Syncing configs from your local machine

We use a utility named __s3cmd__ to sync a local folder with the remote S3 bucket.

Install s3cmd on your machine as shown [here](https://www.jacksoncage.se/posts/2013/04/08/Sync-files-to-S3-on-Mac-OS-X/).

## 3. We place scripts to sync using s3cmd in ~/Config-prod/Clusters/<clustername>. These scripts sync the production configs for just the projects that are used in the cluster.


# Mounting the S3 bucket into new instances




# References

<http://docs.aws.amazon.com/AmazonECS/latest/developerguide/ecs-agent-config.html>

<http://docs.aws.amazon.com/AmazonECS/latest/developerguide/launch_container_instance.html>

<https://www.jacksoncage.se/posts/2013/04/08/Sync-files-to-S3-on-Mac-OS-X/>