Up till v8.1 ToolTwist has used log4j as it's industry standard logging library. In v8.1 it's time to upgrade to the newer _logback_ library (initiated by the same developer).

### Converting source code
The logback API is almost identical to that of log4j, so the conversion process is quite simple.




### Converting config files
There's a great utility at http://logback.qos.ch/translator/, where you simply paste in the text of your log4j config file, and it will display the equivalent logback config.


### Other links
http://logback.qos.ch/index.html  
http://bachman.pl/devel/logback-maven-config-in-2-minutes/  
http://logback.qos.ch/manual/configuration.html  
http://nilshb.wordpress.com/2009/10/08/rip-log4j-hello-logback/  




