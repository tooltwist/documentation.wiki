#Installing a reverse proxy using Apache  
  
Ensure that port 80 is free on the server.  If you had installed anything else before, disable it, or ensure iptables, the Linux firewall is free for port 80 and no forwarding items are there.  
  
###Install Apache  
Use this command  
 
    yum install httpd  

to install apache  
  
###Ensure Apache is on the system startup  
Check using this command to see if Apache is there on system startup  
  
    chkconfig --list | grep httpd  
  
If everything is marked off, then use this command to turn Apache on for runlevels 2, 3 and 5.  
  
    chkconfig --level 235 httpd on  
  
Use this command to ensure Apache is started  
  
    service httpd start  

  
###Setup reverse proxy config in Apache  
  
