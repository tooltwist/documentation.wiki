This modification provides a few benefits:

1. Widgets are loaded using XD rather than XData, so the _FastXML_ parser is used rather than the old DOM parser. This runs much faster, and is also easier on the Java heap.

2. Widget properties are now loaded independently of the properties 

### Converting widgets
The method WbdWidget.loadPropertiesFromXml() now has different parameters, and all widgets that override this method will need to be converted. It's a simple conversion, and the errors reported in Eclipse will guide you through the process.

Basically, you just need to replace the type of the parameter in the method signature, from:

    protected void loadPropertiesFromXml(WbdGenerator generator, WbdWidget widget, XNodes node) throws WbdException

to

    	protected void loadPropertiesFromXml(WbdGenerator generator, WbdWidget widget, XSelector node) throws WbdException, XDException

then correct the errors as they display:

XNodes -> XSelector  
getText -> getString  
getNodes -> select  

--