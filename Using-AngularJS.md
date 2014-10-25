(Work In Progress)
The following steps were used to create pages using AngularJS for the TrackMotion project.

#### Mustache Page
- in Eclipse, copy the `mustachePage` and `mustachePageTemplate` widgets from ttWbd and rename them `angularPage` and `angularPageWidget`.
- in angularPage/0.1/template.mustache, add or remove JSP code according to your project.
- modify the html tag:

        <html ng-app="trackmotionApp">

- add below the body:

        <script src="//cdnjs.cloudflare.com/ajax/libs/angular.js/1.2.10/angular.min.js"></script>
        <script src="//cdnjs.cloudflare.com/ajax/libs/angular.js/1.2.10/angular-route.min.js"></script>

(NOT FINISHED)