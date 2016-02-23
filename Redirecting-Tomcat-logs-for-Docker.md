Most Docker containers send their log output to the console, so it can be displayed with the `docker logs` commands. Our normal Tomcat setup writes output to either the Tomcat default location (`$TOMCAT_HOME/logs/catalina.out`) or to `$TOOLTWIST_HOME/logs/toolwist*.log`.


During a tooltwist application startup, we redirect the log out using `$TOOLTWIST/conf/logback.xml`. This can be prevented by simply renaming that file.

        $ mv $TOOLTWIST_HOME/conf/logback.xml $TOOLTWIST_HOME/conf/logback.xml-unused

Alternatively, edit logback.xml and include or update these sections:  

    <appender name="STDOUT" class="ch.qos.logback.core.ConsoleAppender">
      <encoder>
        <pattern>%d %-5p %c{1} - %m%n</pattern>
      </encoder>
    </appender>
    
    <root level="DEBUG">
      <appender-ref ref="STDOUT"/>
    </root>



To redirect the output of Tomcat to the console, ...to be continued...