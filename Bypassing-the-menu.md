The ToolTwist menu can be bypassed by using a login redirector.

For the Designer, this done with config/conf/loginRedirect.xml:

    <redirect>
    	<enabled>true</enabled>
    	<class>tooltwist.wbd.RedirectToDesignerUIM</class>
    </redirect>


If you wish to return to using the menu, change *enabled* to false.


--