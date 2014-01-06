
#### Installing the OS.
This is from an old version of VMWare, but gives the idea...

http://www.deepshiftlabs.com/dev_blog/?p=1571&lang=en-us

#### Getting the network running
To get to the internet via the host machine, we need eth0. Some site recommend using _VMWare Tools_ but they won't work yet - to install them you need to install perl and a few other things, but you don't have network access to get them. Instead follow the second answer here:

http://serverfault.com/questions/386033/no-network-connectivity-for-my-centos-6-installed-in-vmware-fusion-in-macosx-lio

    Create this file: /etc/sysconfig/network-scripts/ifcfg-eth0 containing these lines  

    DEVICE="eth0"  
    ONBOOT="yes"  
    BOOTPROTO="dhcp"  

    ...and restart your networking with 'sudo service network restart' and your eth should pull an IP via DHCP.

You might already have the config file. If so, just check that `ONBOOT="yes"`.

#### Install VMWare Tools (probably optional)
First install the prerequisites:

http://www.ehowstuff.com/how-to-install-vmware-tools-on-centos-6-3/


