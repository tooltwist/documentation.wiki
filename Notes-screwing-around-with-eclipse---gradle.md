
If 'Deployment Assembly' goes missing, add this to .project:

    <nature>org.eclipse.wst.common.modulecore.ModuleCoreNature</nature>

If your Web Fragment project gets turned into a Utility project, change .settings/org.eclipse.wst.common.project.facet.core.xml to look like this:


    <?xml version="1.0" encoding="UTF-8"?>
    <faceted-project>
      <runtime name="Apache Tomcat v7.0"/>
      <fixed facet="jst.webfragment"/>
      <fixed facet="java"/>
      <fixed facet="wst.jsdt.web"/>
      <installed facet="java" version="1.7"/>
      <installed facet="jst.webfragment" version="3.0"/>
      <installed facet="wst.jsdt.web" version="1.0"/>
    </faceted-project>
