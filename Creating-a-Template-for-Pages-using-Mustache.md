A Mustache Page allows you define what will be in the generated code, other than what is defined in the Designer. In most cases it defines the _<head>_

There is no specific requirement to generate JSP code, however at this stage the output will be written to a JSP file (Oct 2013).

With a regular widget, the user is often allowed to edit the CSS, Javascript and Mustache template. For pages however this is not allowed, or else every page would have it's own template, etc. To provide consistency and reduce maintenance, the same page definition should be used for many pages. To do this, all pages of the same type share a single definition, provided by a widget that is not normally shown in the Designer - a _silent_ widget.

When the user uses the _New..._ menu to create a new _Mustache Page_, the newly created conf.xml will contain the reference to the silent widget.

    <linkedWidget>toolbox.mustachePage</linkedWidget>


### The Silent Widget

    <widget>
      <widgetType>silent</widgetType>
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