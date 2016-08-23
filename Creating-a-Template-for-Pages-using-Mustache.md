A Mustache Page allows you define what will be in the generated code, other than what is defined in the Designer. In most cases it defines the _<head>_

There is no specific requirement to generate JSP code, however at this stage the output will be written to a JSP file (Oct 2013).

With a regular widget, the user is often allowed to edit the CSS, Javascript and Mustache template. For pages however this is not allowed, or else every page would have it's own template, etc. To provide consistency and reduce maintenance, the same page definition should be used for many pages. To do this, all pages of the same type share a single definition, provided by a widget that is not normally shown in the Designer - a _silent_ widget.

When the user uses the _New..._ menu to create a new _Mustache Page_, the newly created conf.xml will contain the reference to the silent widget.


# Steps

### Create an invisible widget

First we create a page widget that will be invisible (silent), but will be cloned to form new pages.

1. Select `File->New...` and then `Mustache Widget`. Enter a new name, such as `myprojectPage`.

2. Edit `conf.xml` to match the following:

        <widget>
        <!--
          <widgetType>silent</widgetType>
        -->
          <widgetClass>tooltwist.wbd.MustachePageWidget</widgetClass>
          <editableSnippet>
            <name>template.mustache</name>
          </editableSnippet>
          <editableSnippet>
            <name>input.json</name>
          </editableSnippet>
          <editableSnippet>
            <name>cssHeader.css</name>
          </editableSnippet>
          <editableSnippet>
            <name>jsHeader.js</name>
          </editableSnippet>
          <editableSnippet>
            <name>conf.xml</name>
          </editableSnippet>
        </widget>

1. Create the page template

        [[^PAGE:DESIGNER_MODE]]<!DOCTYPE html>
        <%@page contentType="text/html; charset=UTF-8"%>
        <%@page errorPage="../tooltwist/basic/error.jsp"%>
        <%@page import="java.text.DateFormat"%>
        <%@page import="tooltwist.misc.DateUtils"%>
        <%@page import="tooltwist.misc.JspHelper"%>
        <%@page import="tooltwist.ecommerce.RoutingUIM"%>

        <%@page import="java.io.FileReader"%>
        <%@page import="java.util.HashMap"%>
        <%@page import="java.util.Iterator"%>
        <%@page import="java.util.Properties"%>

        <%@page import="com.dinaa.data.XData"%>
        <%@page import="com.dinaa.ui.UimData"%>
        <%@page import="com.dinaa.xpc.XpcSecurity"%>

        <%@page import="tooltwist.ecommerce.RoutingUIM"%>
        <%@page import="tooltwist.wbd.SnippetParam"%>
        <%@page import="tooltwist.wbd.WbdException"%>
        <%@page import="tooltwist.wbd.WbdRadioTextProperty"%>
        <%@page import="tooltwist.wbd.WbdRenderHelper"%>
        <%@page import="tooltwist.wbd.WbdSizeInfo"%>
        <%@page import="tooltwist.wbd.WbdStringProperty"%>
        <%@page import="tooltwist.wbd.WbdSession"%>
        <%@page import="tooltwist.wbd.WbdProductionHelper"%>
        <%@page import="tooltwist.wbd.WbdCache"%>
        [[PAGE:importCode]] 
        <%
          String jspName = "drinkcircle-page";
          JspHelper jh = JspHelper.getJspHelper(pageContext, jspName);
        [[&PAGE:preFetchCode]]
        %>
        <html>
          <head>
            <meta charset="utf-8">
            <meta http-equiv="X-UA-Compatible" content="IE=edge">
            <title>[[PAGE:pageTitle]]</title>
            <meta name="viewport" content="width=device-width, initial-scale=1.0">
            <meta name="description" content="[[PAGE:descriptionMetatag]]">
            <meta name="keywords" content="[[PAGE:keywordMetatag]]">
            <meta name="generator" content="ToolTwist"/>

            <link rel="icon" type="image/x-icon" href="//dbgw6333l9sbi.cloudfront.net/curia-studylane/curia.studylane.images.favicon.ico">
        [[#PAGE:canonicalUrl]]  
            <link rel="canonical" href="\[\[PAGE:canonicalUrl]]">  
        [[/PAGE:canonicalUrl]]  
            <!-- Bootstrap -->
            <link href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/css/bootstrap.min.css" rel="stylesheet" integrity="sha384-BVYiiSIFeK1dGmJRAkycuHAHRg32OmUcww7on3RYdg4Va+PmSTsz/K68vbdEjh4u" crossorigin="anonymous">
            <link href="https://maxcdn.bootstrapcdn.com/font-awesome/4.6.3/css/font-awesome.min.css" rel="stylesheet" integrity="sha384-T8Gy5hrqNKT+hzMclPo118YTQO6cYprQmhrYwIiQ/3axmI1hQomh7Ud2hPOy8SP1" crossorigin="anonymous">

        [[#NOTYET]]
            <!-- HTML5 shim and Respond.js IE8 support of HTML5 elements and media queries -->
            <!--[if lt IE 9]>
              <script src="../../assets/js/html5shiv.js"></script>
              <script src="../../assets/js/respond.min.js"></script>
            <![endif]-->
        [[/NOTYET]]

        [[&PAGE:headerCode]]
          </head>
          <body>
        [[&PAGE:topCode]]
        [[/PAGE:DESIGNER_MODE]]

              [[#NOMORE]]
              [[&PAGE:GENERATED_HTML_FOR_CHILD]]
              [[/NOMORE]]



        [[#DESIGNER_MODE]]
        <div class="ttDesigner-region-label">before page</div>
        [[/DESIGNER_MODE]]
        [[&CHILD-FLOW-before-page]]


        [[#DESIGNER_MODE]]
        <div class="ttDesigner-region-label">body</div>
        [[/DESIGNER_MODE]]
        [[&CHILD-FLOW-body]]


        [[#DESIGNER_MODE]]
        <div class="ttDesigner-region-label">after-page</div>
        [[/DESIGNER_MODE]]
        [[&CHILD-FLOW-after-page]]



        [[^PAGE:DESIGNER_MODE]]
            <!-- jQuery (necessary for Bootstrap's JavaScript plugins) -->
            <script   src="https://code.jquery.com/jquery-3.1.0.min.js"   integrity="sha256-cCueBR6CsyA4/9szpPfrX3s49M9vUU5BgtiJj06wt/s="   crossorigin="anonymous"></script>
            <!-- Include all compiled plugins (below), or include individual files as needed -->
            <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/js/bootstrap.min.js" integrity="sha384-Tc5IQib027qvyjSMfHjOMaLkfuWVxZxUPnCJA7l2mCWNIpG9mGCD8wGNIcPD7Txa" crossorigin="anonymous"></script>
          </body>
        [[&PAGE:bottomCode]]
        </html>
        [[/PAGE:DESIGNER_MODE]]


### Create the 

If you are currently working on the silent widget, the _<widgetType>_ element can be commented so it is shown in the Designer. When you finish working on the widget add that entry back, because you don't want users of the Designer trying to drag in onto a page.

### The template widget
This widget gets displayed in the _New..._ menu.

    <widget>
      <widgetType>template</widgetType>
      <widgetClass>tooltwist.wbd.MustachePageWidget</widgetClass>
      <linkedWidget>toolbox.mustachePage</linkedWidget>
      <idWithinRootWidget>0</idWithinRootWidget>
      <label>Mustache Page Widget</label>
      <description>Create a new page that uses the Mustache template language. See http://mustache.github.io for details.</description>
      <cell>
    	<widget>
    	  <widgetClass>tooltwist.wbd.GridWidget</widgetClass>
    	  <idWithinRootWidget>1</idWithinRootWidget>
    	  <linkedWidget>toolbox.grid</linkedWidget>
    	  <cols>1</cols>
    	  <rows>1</rows>
    	  <align>center</align>
    	  <valign>top</valign>
    	</widget>
      </cell>
    </widget>


### The template for Mustache

There are a few important parts to this template:

1. In Designer mode, the page ___must not___ include any Javascript or CSS that will corrupt the Designer. The  _PAGE:DESIGNER_MODE_ variable can be used to determine the mode, as shown below.

2. The content of the page, as defined using the Designer, is added using _PAGE:GENERATED_HTML_FOR_CHILD_. In the Designer this will be replaced with code to allow editing of the page. In production it gets replaced with the generated page layout.

3. Code produced by any "Code Inserters" can be accessed via:

		PAGE:importCode  
		PAGE:preFetchCode  
		PAGE:headerCode  
		PAGE:topCode  
		PAGE:bottomCode

4. Details of the navpoint and page are provide by:

		PAGE:navpointId  
		PAGE:pageWidget  
		PAGE:pageTitle  
		PAGE:descriptionMetatag  
		PAGE:keywordMetatag  
		PAGE:canonicalUrl  

For an example template, look at ttWbd/widgets/toolbox/mustachePage/8.2/template.mustache.

--