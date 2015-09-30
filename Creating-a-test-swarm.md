These steps are used to create a new test swarm on Digital Ocean.

Note 1 - that this is only required to create a completely new swarm

Note 2 - It is recommended that scripts are used to run all the commands shown here, so they can be rerun if there are ever any problems.


### Step 1 - Register a new Swarm
This step is used to get a _Swarm Token_. This token is used by Docker machines to attach to the swarm, using a discovery service provided by Docker. To get a token, run the following command on _any_ Docker machine.

    $ docker run --rm swarm create
    Unable to find image 'swarm:latest' locally
    latest: Pulling from library/swarm
    28d9e4361d1b: Pull complete  
    ...
    library/swarm:latest: The image you are pulling has been verified. Important: image verification is a tech preview feature and should not be relied on to provide security.
    Digest: sha256:1502dd0c1d778d4f5e75d47820dd858ac1f67aa59c178f3244de17ccbde0067f
    Status: Downloaded newer image for swarm:latest
    b7798763f46abcdef2fa750e0e1234cf


Take note of last line of the output - you will need this SWARM_TOKEN used to identify the swarm from this point forward.

Note that this command does not run the discovery service - it simply contacts the discovery server to register a new swarm. There is no need to run this command where the swarm will be created (e.g. at DigitalOcean) - it's quite okay to run this on your own machine.

### Step 2 - Get an ACCESS_TOKEN from Digital Ocean
Log in to Digital Ocean, go to the _API_ page and the _Your Apps_ tab, and generate a new token. Remember this token - it isn't shown again - as we'll use it as DO_ACCESS_TOKEN in the scripts below.

### Step 3 - Create the Swarm Master
Here we create a new virtual machine running Docker at Digital Ocean, to run the Swarm Master. This machine will be part of the swarm, but will also run a Docker container responsible for monitoring the other nodes in the swarm. Create a file named `createMaster.sh`, and replace the variables to the top.

    DO_ACCESS_TOKEN=12345b3e5c2abcda0242f28zyxwecf310098762f27ae1fabcdb1745accfdfbcb
    SWARM_TOKEN=b7798763f46abcdef2fa750e0e1234cf
    SWARM_NAME=philtest
    REGION=sgp1
    SIZE=4gb
    
    SERVER_NAME=${SWARM_NAME}-master
    docker-machine create --driver digitalocean \
		--digitalocean-access-token ${DO_ACCESS_TOKEN} \
		--digitalocean-region ${REGION} \
		--digitalocean-size ${SIZE} \
		--swarm \
		--swarm-master \
		--swarm-discovery token://${SWARM_TOKEN} \
		${SERVER_NAME}

Notice the SWARM_TOKEN must be replaced with the token you obtained in step 1.

You can find out the running machines at any time using:

    docker-machine ls


### Step 4 - Creating Swarm Nodes
A swarm node is created in the same way as the master, but without the `--swarm-master` parameter. Note that the server name is made unique by adding the current process ID as a suffix. This can be replaced with some other way of creating unique names if you prefer.

Create a file named `createWorker.sh`, and replace the variables to the top.


    DO_ACCESS_TOKEN=12345b3e5c2abcda0242f28zyxwecf310098762f27ae1fabcdb1745accfdfbcb
    SWARM_TOKEN=b7798763f46abcdef2fa750e0e1234cf
    SWARM_NAME=philtest
    REGION=sgp1
    SIZE=4gb
    
    SERVER_NAME=${SWARM_NAME}-worker-$$
    docker-machine create --driver digitalocean \
		--digitalocean-access-token ${DO_ACCESS_TOKEN} \
		--digitalocean-region ${REGION} \
		--digitalocean-size ${SIZE} \
		--swarm \
		--swarm-discovery token://${SWARM_TOKEN} \
		${SERVER_NAME}

### Step 5

Once the swarm is running, check the state of the machines:

    $ docker-machine ls

    $ eval "$(docker-machine env swarm-master-real)"
    $ docker ps
    CONTAINER ID        IMAGE               COMMAND                CREATED             STATUS              PORTS                              NAMES
    fc58ed2688f3        swarm:latest        "/swarm join --addr    5 hours ago         Up 5 hours          2375/tcp                           swarm-agent          
    a15d1bc407f6        swarm:latest        "/swarm manage --tls   5 hours ago         Up 5 hours          2375/tcp, 0.0.0.0:3376->3376/tcp   swarm-agent-master   

