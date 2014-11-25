(ongoing work)
In v8.4 we split ToolTwist into additional jar files, allowing projects to exclude functionality not required in a production environment. This should allow for faster builds, reduce possible vectors for hacking attacks, and also reduce the number of dependant jars that get dragged into builds.

[[Changes to tooltwist.jar in v8.4]]  

