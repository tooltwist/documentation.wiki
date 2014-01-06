#### Installing Minimal Centos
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

#### Install sshd

http://www.cyberciti.biz/faq/centos-ssh/

The firewall or config might be okay without changes, so try it before making changes.

Using ssh to accesses the VM has the advantage that you can more easily cut and paste URLs and commands from your browser (here), and you can also install things in parallel (but be careful if reboots are required).

To get the IP address so you can ssh to this server from the host machine, run `ifconfig`.


#### Install VMWare Tools (probably optional)

http://www.ehowstuff.com/how-to-install-vmware-tools-on-centos-6-3/

#### Install NodeJS
Follow the instructions for Centos here:

https://github.com/joyent/node/wiki/Installing-Node.js-via-package-manager

#### Install JDK
You'll need to download the RPM package from Oracle first, but this needs to be done from a browser so you can accept Oracle's license terms, and that results in the package being downloaded to your local machine (the host of the Centos VM).

Download the *Java SE Development Kit 7u45* Linux x64 RPM package from here...

http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html

You can upload it by using Terminal on the host machine:

    # cd ~/Downloads
    # scp jdk-7u45-linux-x64.rpm root@192.168.16.130

On the VM, try this:



#### Install Gradle
Later this will be installed automatically by the `tooltwist` command.

http://www.gradle.org/installation

#### Install Ruby (maybe not in the future)
Install Ruby using RVM (Ruby Version Manager):

http://www.ruby-lang.org/en/downloads/

    # curl -L https://get.rvm.io | bash -s stable --ruby

#### Install ImageMagick


--