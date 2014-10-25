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


(NOT FINISHED)