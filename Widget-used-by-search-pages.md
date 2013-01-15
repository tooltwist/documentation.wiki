For _Search_ Navpoints, the page will be chosen according to the following rules:

1. A user specified a page widget specified on the navpoint tab.  


2. If the project contains a widget named `<projectName>.pages.search` it will be used.  


3. A config variable named `defaultSearchPage`.  


If none of these can be found, an error will be written to the log file, and it will attempt to use a widget named `pages.search`, which probably doesn't exist and will lead to a page generation error being reported.

    


--