    <?xml version="1.0" encoding="iso-8859-1"?>
    <config>
        <!-- mode: eclipse, designer, controller, website --> 
        <mode>eclipse</mode>
        <developmentMode>core</developmentMode>                         
        <fsaLookAndFeel>style1</fsaLookAndFeel>                         
        <useFastXml>Y</useFastXml>
        <urlDebugMessages>Y</urlDebugMessages>                          
        <uiMappingDebugMessages>Y</uiMappingDebugMessages>
        <unitTestSnippets>N</unitTestSnippets>
        <footprintDebugMessages>Y</footprintDebugMessages>

        <coreConfigDir>/Users/philipcallender/Development/eclipse-kepler/webdesign/config</coreConfigDir>
        <customConfigDir>/Users/philipcallender/Development/eclipse-kepler/webdesign/config</customConfigDir>
        <siteSpecificConfigDir>/Users/philipcallender/Development/eclipse-kepler/site-conf/conf</siteSpecificConfigDir>
        <pluginConfigDir>/Users/philipcallender/Development/eclipse-kepler/config_plugin</pluginConfigDir>
        <develDir>/Users/philipcallender/Development/eclipse-kepler</develDir>
        <binDir>/tooltwist/tooltwist_osx_8.0-beta/bin</binDir>
        <webappsDir>/Users/philipcallender/Development/eclipse-kepler/ttsvr/src/main/webapp</webappsDir>
        <webappPrefix>/ttsvr</webappPrefix>
        <webdesignProjectsDir>/Users/philipcallender/Development/eclipse-kepler/webdesign</webdesignProjectsDir>
        <extensionProjectsDir>/Users/philipcallender/Development/eclipse-kepler</extensionProjectsDir>
        <currentWebapp>webdesign</currentWebapp>

        <project>
            <name>ttStd</name>
            <type>directory</type>
            <path>ttStd/config</path>
        </project>
        <project>
            <name>tooltwist</name>
            <type>directory</type>
            <path>tooltwist/config</path>
        </project>
        <project>
            <name>ttWbd</name>
            <type>directory</type>
            <path>ttWbd/config</path>
        </project>
        <project>
            <name>myproject</name>
            <type>directory</type>
            <path>myproject/config</path>
        </project>
        <project>
            <name>webdesign</name>
            <type>directory</type>
            <path>webdesign/config</path>
        </project>


        <webapp>
            <name>webdesign</name>
            <mainProject>myproject</mainProject>
            <application>webdesign</application>
            <dbType>mysql</dbType>
            <jdbcDriver>com.mysql.jdbc.Driver</jdbcDriver>
            <dbUrl>jdbc:mysql://[[hostname]]:[[port]]/[[dbname]]?useUnicode=true&amp;zeroDateTimeBehavior=convertToNull&amp;jdbcCompliantTruncation=false</dbUrl>
            <username>root</username>
            <hostname>localhost</hostname>
            <port>38089</port>
            <dbname>tooltwist</dbname>
            <loginUrl>/tooltwist/basic/login.jsp</loginUrl>
            <logoutUrl>/tooltwist/basic/loggedOut.jsp</logoutUrl>
            <badLoginUrl>/tooltwist/basic/badLogin.jsp</badLoginUrl>
            <timeoutUrl>/tooltwist/basic/timeout.jsp</timeoutUrl>
            <errorUrl>/tooltwist/basic/error.jsp</errorUrl>
            <projectLayer>ttStd</projectLayer>
            <projectLayer>ttWbd</projectLayer>
            <projectLayer>tooltwist</projectLayer>
            <projectLayer>myproject</projectLayer>
            <projectLayer>webdesign</projectLayer>
            <defaultUserPreferences>
            </defaultUserPreferences>

            <config>
                <sitename>mySite</sitename>
                <designPublishDir>/Users/philipcallender/Development/eclipse-kepler/ttsvr/src/main/webapp</designPublishDir>
                <productionPublishDir>/Users/philipcallender/Development/eclipse-kepler/ttsvr/src/main/webapp</productionPublishDir>
                <thumbnailsDir>/Users/philipcallender/Development/eclipse-kepler/ttsvr/src/main/webapp/thumbnails</thumbnailsDir>
                <infoNavpoints>infoblock</infoNavpoints>
                <designerGenerateDirectory>/Users/philipcallender/Development/eclipse-kepler/ttsvr/src/main/webapp/ttsvr</designerGenerateDirectory>
                <controllerHome>/ControllerV8</controllerHome>
            </config>
        </webapp>
        <user>
            <name>adm</name>
            <description>Administrator</description>
            <password>demosystem</password>
            <privileges>aXTDFRMU</privileges>
        </user>
    </config>



