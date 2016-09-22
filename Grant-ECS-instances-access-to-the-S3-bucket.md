(This step only need to be performed once for each ECS account)


Open the Identity and Access Management (IAM) console at https://console.aws.amazon.com/iam/.

- In the navigation pane, choose Roles.

- Choose the IAM role you use for your container instances (this role is likely titled ecsInstanceRole). For more information, see Amazon ECS Container Instance IAM Role.

- Under Managed Policies, choose Attach Policy.

- On the Attach Policy page, type S3 into the Filter field to narrow the policy results.

- Check the box to the left of the AmazonS3ReadOnlyAccess or AmazonS3FullAccess policy and click Attach Policy.
