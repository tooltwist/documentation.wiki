For _Search_ Navpoints, the page will be chosen according to the following rules:

1. A user specified a page widget specified on the navpoint tab.  


2. If the project contains a widget named ___projectName___._pages.search_ it will be used.  


3. A config variable named _defaultSearchPage__.  


If none of these can be found, an error will be written to the log file, and it will attempt to use a widget named _pages.search_, which probably doesn't exist and will lead to a page generation error being reported.

    


--