Mustache templates can act as _container widgets_.  In other words, they can provide areas that can be used to drag and drop other widgets in the Designer.

To define a "drop area", simply define a template variable such as this within the template HTML.

    [[&CHILD-SOMENAME]]  

Normally you would replace "SOMENAME" with a unique name relevant to the drop area. For example "CHILD-HEADER" or "CHILD-NAVBAR", etc.

**Important:* This variable must be defined without spaces, or it won't work.


#### Prerequisites

This functionality works since ttWbd-8.4.0-SNAPSHOT.jar (2015-03-18).
