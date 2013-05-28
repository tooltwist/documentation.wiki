### Tools for defining, editing, and testing JSON

[Apiary](http://apiary.io) is a cloud based service that acts as a proxy and monitors calls to your REST services, checking for compliance. It also has some api definition/documentation ability, but looks a bit simple.  

<http://www.jsonschema.net> converts JSON <--> JSONSchema.  A wonderful online tool, 100% javascript based.  

[Orderly](http://orderly-json.org/tryit) is a language that simplifies defining JSON. Good online utility to convert back and forth. Orderly<-->JSONSchema.  

[IOdocs](https://github.com/mashery/iodocs) is a JSON API definition tool with ability to call services. Looks great. Easy to install on Node. May have a problem defining the body sent to POST requests. Not much space to define complicated input or output JSON.  

[Alpaca](http://www.alpacajs.org) generates HTML forms from JSONSchema. Looks a bit simplistic - not sure it would handle complex data. Generates for bootstrap, jQuery, jQueryMobile, and some sort of AMD (Asynchronous Module Definition) file.  

[Onde](http://exavolt.github.io/onde/) creates complex forms from JSONSchemas. Looks good, but only saves data to disk.  

[JSONForm](https://github.com/joshfire/jsonform) is supposed to create HTML forms from a JSONSchema, but I couldn't get their 'playground' example working (didn't try long).  

[Carte](https://github.com/devo-ps/carte) is a tool used to create intentionally simple REST documentation, in the form of static HTML pages (using Jekyll). Not intended to be used to call the REST services.  

[Swagger](https://developers.helloreverb.com/swagger/) is similar to iodocs and creates great looking REST documentation, with the ability to call the REST services. It appears to take a lot of effort to install, as it requires installing their proprietary Scala-based web server (Scalatra). I saw mention of the ability to install in on Node, but didn't try it out.  

[Matic](https://github.com/mattyod/matic) produces clean, [simple web documentation](http://mattyod.github.io/matic-example/) from an HTML Schema. This might be worth embedding in ToolTwist. It's an early stage project that could be worth watching).  

[JSON-EDIT](https://github.com/marianoguerra/json-edit) creates input forms from JSONSchemas. Very comprehensive, even though the site looks crappy.

<http://json-schema.org> - various links related to JSONSchema.  

An awesome list of JSON editing tools can be found [here](http://stackoverflow.com/questions/998832/gui-based-or-web-based-json-editor-that-works-like-property-explorer).

### Tools for Documenting Javascript

[Doxx](http://fgribreau.github.io/doxx/docs/dir.js.html) shows comments and source code interleaved. Nice output. 

[Docco](http://jashkenas.github.io/docco/) also produces great looking comments and code interleaved (similar to Doxx).

[JSDOC](https://github.com/jsdoc3/jsdoc) produces output similar to Javadoc.

[YuiDoc](http://yui.github.io/yuidoc/) is the tool from Yahoo that produces great looking documentation, but is probably overkill for most projects. It seems very well suited to documenting Object-Oriented Javascript modules, but might not work so well with Node modules (not confirmed).

### Related Topics

#### Examples of god JSON documentation
<http://dev.librato.com/v1/post/dashboards>

#### Guidelines for writing JSON documentation
<https://developer.atlassian.com/display/DOCS/Atlassian+REST+API+Design+Guidelines+version+1>
