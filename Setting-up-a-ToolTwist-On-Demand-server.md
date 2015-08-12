A ToolTwist On-Demand server allows new instances of ToolTwist to be fired up at will.

A Docker server is used, which fires up Docker containers to run the individual ToolTwist instances. Nginx is used as a proxy server to route requests to the appropriate Docker container.

At the time of writing this is only being used to run instances of the Designer.

By default, this server will create a new instance any time an unrecognised URL is called. Care must be taken therefore with who knows the actual URL in use. This automatic-spawning can be disabled, as discussed below.


## Configuring the Server

#### The Server

1. Start a new Digital Ocean Droplet, for the 'Docker' image.

1. Before proceeding, set up DNS entries to this new server. The following entires set up subdomains like `fred.tooltwist.website`.

        HOST NAME       IP ADDRESS/ URL      RECORD TYPE  
        @               128.199.237.125      A (address)  
        www             tooltwist.website.   CNAME (Alias)  
        *               tooltwist.website.   CNAME (Alias)  

1. Log on as root. We use root for everything in this process, as it avoids Docker permission problems. Note that the webservers are safely run inside Docker containers, so this provides minimum security risk.

1. Install git

      $ apt-get install git

1. Create a directory for container files.

      $ mkdir /root/volumes

#### docker-designer  
Prepare a docker image for ToolTwist:

    $ cd /root
    $ git clone https://github.com/tooltwist/docker-designer.git
    $ cd docker-designer
    $ cp env.sh-digitalocean env.sh
    $ ./build.sh

#### tooltwist-spawner
This is a Docker container that receives all unmapped requests to the server. For example _somejunk_.fickle.ninja. It peels off the subdomain name, and fires up a new docekr-designer container to handle the requests.

    $ cd /root
    $ git clone https://github.com/tooltwist/tooltwist-spawner.git


Now build the Docker image for the spawner:

    $ cd tooltwist-spawner
    $ cp env.sh-linux env.sh
    $ vi env.sh     (set the domain name)
    $ ./build.sh

Start the proxy, and the spawner:

    $ ./start-proxy.sh
    $ ./start-spawner.sh



