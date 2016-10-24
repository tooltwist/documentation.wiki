## Beware of old documentation

![2016-10-25_03-28-23](https://cloud.githubusercontent.com/assets/848697/19660670/51c1d554-9a63-11e6-8f06-873426b927e1.png)


## Getting started

See http://docs.aws.amazon.com/cli/latest/userguide/cli-chap-getting-set-up.html

## Useful commands

Install:

    $ sudo curl -o /usr/local/bin/ecs-cli https://s3.amazonaws.com/amazon-ecs-cli/ecs-cli-darwin-amd64-latest
    $ sudo chown philipcallender /usr/local/bin/ecs-cli


CLI Reference:

http://docs.aws.amazon.com/cli/latest/reference/ecs/


Choose a cluster:

    ecs-cli configure --region ap-southeast-1 --access-key AKIAJ33UO6OIJSG55EPQ --secret-key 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 --cluster dc-practise

View what is running:

    $ ecs-cli ps
    Name                                              State    Ports                                                         TaskDefinition
    8a1050f9-9e4c-42e8-b2e9-c8156012046e/ttauth2      RUNNING  54.179.168.225:62321->9090/tcp                                dc-practise-task:6
    8a1050f9-9e4c-42e8-b2e9-c8156012046e/tea          RUNNING  54.179.168.225:62323->3000/tcp                                dc-practise-task:6
    8a1050f9-9e4c-42e8-b2e9-c8156012046e/curia        RUNNING  54.179.168.225:62322->4000/tcp                                dc-practise-task:6
    8a1050f9-9e4c-42e8-b2e9-c8156012046e/drinkcircle  RUNNING  54.179.168.225:62300->8080/tcp                                dc-practise-task:6

