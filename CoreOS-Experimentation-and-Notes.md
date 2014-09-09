
#### cAdvisor
This tool is great for monitoring the performance (CPU, memory, network) of Docker containers.

#### Fleet API
This is enabled by setting extra parameters to the CoreOS config (fleet.socket).

    #cloud-config

    coreos:
      etcd:
        # generate a new token for each unique cluster from https://discovery.etcd.io/new
        discovery: https://discovery.etcd.io/21c642a255f72bd566439367785cc45c
        # multi-region deployments, multi-cloud deployments, and droplets without
        # private networking need to use $public_ipv4
        addr: $private_ipv4:4001
        peer-addr: $private_ipv4:7001
      units:
        - name: etcd.service
          command: start
        - name: fleet.socket
          command: start
          content: |
            [Socket]
            ListenStream=7070
            Service=fleet.service
    
            [Install]
            WantedBy=sockets.target
    
        - name: fleet.service
          command: start

This allows fleet to be accessed via http://<hosturl>:7070/v1-alpha/machines

        {"machines":[
            {"id":"0277bc7109c84589be8bdf3ce58ba01d","primaryIP":"169.254.30.228"},
            {"id":"dc7d6423c97843d29b704911f187d18c","primaryIP":"169.254.156.94"},
            {"id":"f3f94fdeb45040cbb0c513d1fe694301","primaryIP":"169.254.13.134"}
        ]}

Strangely, this command returned details about all the servers in the coreOS cluster, with IP addresses unrelated to the private or public IP addresses of the DigitalOcean servers on which they were running.

From the Digital Ocean console:

**Public Network**  
IP Address:	128.199.190.70  
Gateway:	128.199.128.1  
Netmask:	255.255.192.0  

**Private Network**  
Private IP:	10.130.207.238  
Netmask:	255.255.0.0  

Logging onto the CoreOS box (which is also a Docker box, and is running fleet) the `ifconfig` command returned the following:

        docker0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
                inet 172.17.42.1  netmask 255.255.0.0  broadcast 0.0.0.0
                ...
        
        eth0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
                inet 169.254.156.94  netmask 255.255.0.0  broadcast 169.254.255.255
                ...
        
        eth1: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
                inet 10.130.207.238  netmask 255.255.0.0  broadcast 10.130.255.255
                ...
        
        lo: flags=73<UP,LOOPBACK,RUNNING>  mtu 65536
                inet 127.0.0.1  netmask 255.0.0.0
                ...

From one CoreOS instance I could not ping the others due to a _No Route to Host_ error (probably due to the netmask).

Within a Docker Container:

    # ifconfig
    eth0      Link encap:Ethernet  HWaddr 36:12:7b:27:e6:e8  
              inet addr:172.17.0.2  Bcast:0.0.0.0  Mask:255.255.0.0
              ...
    
    lo        Link encap:Local Loopback  
              inet addr:127.0.0.1  Mask:255.0.0.0
              ...


IP Addresses