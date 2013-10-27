Phil, 27th October 2013  

1. If 'Deployment Assembly' goes missing, add this to .project:
<http://stackoverflow.com/questions/8399885/eclipse-deployment-assembly-does-not-appear-in-properties>

    <nature>org.eclipse.wst.common.modulecore.ModuleCoreNature</nature>


1. If your Web Fragment project gets turned into a Utility project, change .settings/org.eclipse.wst.common.project.facet.core.xml to look like this:


    \<?xml version="1.0" encoding="UTF-8"?\>  
    \<faceted-project\>  
          \<runtime name="Apache Tomcat v7.0"/>  
          \<fixed facet="jst.webfragment"/>  
          \<fixed facet="java"/>  
          \<fixed facet="wst.jsdt.web"/>  
          \<installed facet="java" version="1.7"/>  
          \<installed facet="jst.webfragment" version="3.0"/>  
          \<installed facet="wst.jsdt.web" version="1.0"/>  
    \</faceted-project>  

1. If your project won't build because class `javax.servlet.ServletException` cannot be found, got to the project properties->Java Build Path->Libraries->Add Library...->Server Runtime->Apache Tomcat v7.0. ___TODO: I need to  find a way to specify this in build.gradle___.