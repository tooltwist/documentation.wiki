A Mustache Page allows you define what will be in the generated code, other than what is defined in the Designer. In most cases it defines the _<head>_

There is no specific requirement to generate JSP code, however at this stage the output will be written to a JSP file (Oct 2013).

With a regular widget, the user is often allowed to edit the CSS, Javascript and Mustache template. For pages however this is not allowed, or else every page would have it's own template, etc. To provide consistency and reduce maintenance, the same page definition should be used for many pages. To do this, all pages of the same type share a single definition, provided by a widget that is not normally shown in the Designer - a _silent_ widget.

When the user uses the _New..._ menu to create a new _Mustache Page_, the newly created conf.xml will contain the reference to the silent widget.

    <linkedWidget>toolbox.mustachePage</linkedWidget>


### The Silent Widget

    <widget>
      <widgetType>silent</widgetType>
      <widgetClass>tooltwist.wbd.MustachePageWidget</widgetClass>
    </widget>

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

Here is an example template:

    \[\[^PAGE:DESIGNER_MODE]]<!DOCTYPE html>
    \[[PAGE:importCode]]
    <%
	String jspName = "searchPage";
	JspHelper jh = JspHelper.getJspHelper(pageContext, jspName);
        [\[preFetchCode]]
    %>
    <html>
      <head>
        <title>\[\[PAGE:pageTitle]]</title>
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <meta name="description" content="\[\[PAGE:descriptionMetatag]]">
        <meta name="keywords" content="\[\[PAGE:keywordMetatag]]">
        <meta name="generator" content="ToolTwist" />
    \[\[#PAGE:canonicalUrl]]
        <link rel="canonical" href="\[\[PAGE:canonicalUrl]]">
    \[\[/PAGE:canonicalUrl]]
        <!-- Bootstrap -->
        <link href="//netdna.bootstrapcdn.com/bootstrap/3.0.0/css/bootstrap.min.css" rel="stylesheet"     media="screen">
        \[\[PAGE:headerCode]]
      </head>
      <body>
    \[\[/PAGE:DESIGNER_MODE]]
        \[\[PAGE:topCode]]
    
    \[\[PAGE:GENERATED_HTML_FOR_CHILD]]
    
    \[\[^PAGE:DESIGNER_MODE]]
        <!-- jQuery (necessary for Bootstrap's JavaScript plugins) -->
        <script src="//code.jquery.com/jquery.js"></script>
        <!-- Include all compiled plugins (below), or include individual files as needed -->
        <script src="//netdna.bootstrapcdn.com/bootstrap/3.0.0/js/bootstrap.min.js"></script>
      </body>

    \[\[PAGE:bottomCode]]
    </html>


\[\[/PAGE:DESIGNER_MODE]]

