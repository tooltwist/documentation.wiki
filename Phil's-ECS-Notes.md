These are my notes while experimenting with Amazon ECS.

http://aws.amazon.com/cli/

#### Install the AWS Client

Check Python. Must be v2.6.5+.

    $ python --version
    Python 2.7.10

Check `pip` is installed. If not:  
(http://stackoverflow.com/questions/17271319/installing-pip-on-mac-os-x)  

    $ sudo easy_install pip

Now install the AWS client:  
(http://docs.aws.amazon.com/cli/latest/userguide/installing.html)  
(http://docs.aws.amazon.com/general/latest/gr/rande.html)  

    $ sudo pip install awscli --ignore-installed six

    $ aws configure
    AWS Access Key ID [None]: xxxxxxxxxxx
    AWS Secret Access Key [None]: xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
    Default region name [None]: ap-southeast-1    (singapore)
    Default output format [None]: 


#### Start containers
(http://docs.aws.amazon.com/AmazonECS/latest/developerguide/ECS_GetStarted.html)  



