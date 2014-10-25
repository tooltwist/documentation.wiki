(Work In Progress)
The following steps were used to create pages using AngularJS for the TrackMotion project.

#### Step 1 - Create the Page
1. in Eclipse, copy the `mustachePage` and `mustachePageTemplate` widgets from ttWbd and rename them `angularPage` and `angularPageWidget`.

1. In `angularPage_template/0.1/conf.xml` update the label and description. Also change `linkedWidget` from _toolbox.mustachePage_ to point to your new _angularPage_ widget (e.g. guroopro_widgets.angularPage).

1. In the ToolTwist Designer, select _misc->Reload cache_ to reload the cache, then _File->New..._ and check that your new page is in the list (probably down the bottom). Check the option is there, but don't create a new page just yet.

1. in angularPage/0.1/template.mustache, add or remove JSP code according to your project.
  - modify the html tag:

          <html ng-app="trackmotionApp">

  - add below the body:

          <script src="//cdnjs.cloudflare.com/ajax/libs/angular.js/1.2.10/angular.min.js"></script>
          <script src="//cdnjs.cloudflare.com/ajax/libs/angular.js/1.2.10/angular-route.min.js"></script>

  - the following is a typical template:

          [[^PAGE:DESIGNER_MODE]]  
          [[PAGE:importCode]]  
          <%  
              //String jspName = "angularPage";  
              //JspHelper jh = JspHelper.getJspHelper(pageContext, jspName);  
          [[&PAGE:preFetchCode]]  
          %>  
                
          <html ng-app>  
            <head>  
              <meta charset="utf-8">  
              <title>[[PAGE:pageTitle]]</title>  
              <meta name="description" content="[[PAGE:descriptionMetatag]]">  
              <meta name="keywords" content="[[PAGE:keywordMetatag]]">  
              <meta name="generator" content="ToolTwist" />  
          [[#PAGE:canonicalUrl]]  
          	<link rel="canonical" href="[[PAGE:canonicalUrl]]">  
          [[/PAGE:canonicalUrl]]              
          [[&PAGE:headerCode]]  
            </head>  
            
            <body>  
          [[&PAGE:topCode]]  
          [[/PAGE:DESIGNER_MODE]]  
      
              <h1>Angular Test</h1>  
              Name:<input ng-model="name" type="text" placeholder="Enter a name"/>  
              <br/><br/>  
              Hello {{name}}  
        
          [[&PAGE:GENERATED_HTML_FOR_CHILDZ]]  
          
          [[^PAGE:DESIGNER_MODE]]  
            </body>  
          [[&PAGE:bottomCode]]            	  
            <script src="//cdnjs.cloudflare.com/ajax/libs/angular.js/1.2.10/angular.min.js"></script>  
            <script src="//cdnjs.cloudflare.com/ajax/libs/angular.js/1.2.10/angular-route.min.js"></script>  
          </html>  
          [[/PAGE:DESIGNER_MODE]]  


(NOT FINISHED)