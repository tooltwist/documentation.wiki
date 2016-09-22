You have a choice when creating a new cluster:

1. Use the _First Run Wizard_

2. Create the Cluster yourself from the ECS Dashboard. In this case you will need to create each of the instances manually.




Creating a new instance: http://docs.aws.amazon.com/AmazonECS/latest/developerguide/launch_container_instance.html


## Using the Wizard

This will create a sample application, and guide you through the process of creating a new cluster. You can remove the sample task later. [Start here](https://ap-southeast-1.console.aws.amazon.com/ecs/home?region=ap-southeast-1#/firstRun)

Notes:
1. Rename the sample application
1. Don't set up an ELB 
1. On the page ZZZZ, in the Advanced section, enter user data as described [here](https://github.com/tooltwist/documentation/wiki/Setting-up-a-new-instance#defining-user-data)