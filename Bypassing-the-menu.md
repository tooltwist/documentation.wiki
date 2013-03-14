The ToolTwist menu can be bypassed by using a login redirector.

For the Designer, this done with config/conf/loginRedirect.xml:

    <redirect>
    	<enabled>true</enabled>
    	<class>tooltwist.wbd.RedirectToDesignerUIM</class>
    </redirect>

If you wish to return to using the menu, change *enabled* to false and restart the server.

### Accessing Maintenance screens

User Maintenance  
http://hostname:38080/ttsvr/login?initialMenuOption=entity_D.phinza.sysUserMaster  

Maintain Roles  
http://hostname:38080/ttsvr/login?initialMenuOption=entity_D.phinza.sysRoles  

User to Role Mapping  
http://hostname:38080/ttsvr/login?initialMenuOption=roleManagement  

User to Group Mapping  
http://hostname:38080/ttsvr/login?initialMenuOption=userGroupMap  

Group to Role Mapping  
http://hostname:38080/ttsvr/login?initialMenuOption=groupRole  

User preferences  
http://hostname:38080/ttsvr/login?initialMenuOption=changePassword  

Change user password  
http://hostname:38080/ttsvr/login?initialMenuOption=admChangeUserPwd  


--