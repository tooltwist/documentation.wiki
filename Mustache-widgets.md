[Mustache](http://mustache.github.io) is a templating language that can be used as an alternative to replace ToolTwist's traditional snippets. It provides two important differences:

* There are no snippet variables passed to the template. All variables used within the template must be provided by the ViewHelper class (previously called a Production Helper).

* Mustache provides _logic-less_ templating. In other words, there is no equivalent of the `<% ... %>` found in JSPs. There is the ability for looping, and conditional insertion of code, but it must be based upon values of a variable provided by the ViewHelper.

* We can test a Mustache template without code by passing a JSON object to supply the data.

The advantage of the Mustache approach is that all logic gets pushed up into the ViewHelper class, rather than being split between the Widget class, a production helper class, and the snippet. This simplifies development, but also allows the programming work and the web design work to be carried out independently.

Note (June 2013): we are in the process of renaming production helpers to be view helpers. This name is more consistent with Mustache, and more correctly represents the _View_ part of the MVC and similar application models.

Another advantage of Mustache is language agnostic:
- The generated code in HTML/CSS/Javascript, without any embedded Java logic, and this will allow ToolTwist to generate to non-Java environments (e.g. Node.js).
- Mustache template engines are available in many languages, including Javascript, meaning that we can also use Mustache to generate code from within the browser.


Before reading further, it's probably best to become familiar with Mustache template syntax [here](http://mustache.github.io/mustache.5.html). It only takes a few minutes.

## Create a simple widget using Mustache
If your widget is simple and requires no specific logic or data access, there is no need to write any Java code. Simply create a new widget directory containing these files:

    $ ls -l widgets/cloudmall_widgets/siteMenu/0.1
    total 32
    -rw-r--r--  1 philipcallender  wheel  890 16 Jun 12:15 conf.xml
    -rw-r--r--  1 philipcallender  wheel    0 16 Jun 12:15 cssHeader.css
    -rw-r--r--  1 philipcallender  wheel  668 28 May 10:20 input.json
    -rw-r--r--  1 philipcallender  wheel  104 16 Jun 12:15 jsHeader.js
    -rw-r--r--  1 philipcallender  wheel  524 16 Jun 12:15 template.mustache

Note  (June 2013): In the near future, we should be able to use the Tooltwist designer create these simple widgets, without using the workbench.

The files cssHeader.css and jsHeader.js contain CSS and Javascript to be included in the generated page, and input.json contains mock data that will be fed into the template when the widget is displayed in the Designer.

In the conf.xml, rather than specifying a Java widget class we have written, we specific the GenericMustacheWidget class.

    <widget>
        <widgetClass>tooltwist.wbd.GenericMustacheWidget</widgetClass>
        <imageFile>/ttsvr/mall/widgetti/icons/bookmark.png</imageFile>
        <sampleImage>/ttsvr/mall/widgetti/icons/bookmark.png</sampleImage>
        <label>Mustache Test</label>

        <editableSnippet>
		<name>template.mustache</name>
        </editableSnippet>
        <editableSnippet>
		<name>input.json</name>
        </editableSnippet>
        <editableSnippet>
		<name>jsHeader.js</name>
        </editableSnippet>
        <editableSnippet>
		<name>cssHeader.css</name>
        </editableSnippet>
    </widget>

## When a ViewHelper is required
If your snippet requires any variables - whether it be data access, parameters from the widget, or the result of some sort of screen logic - then you will need to create a view helper class. The view helper passes values to the template via standard getter functions. For example, if the template is:

    My name is {{name}}.

and the ViewHelper has this method:

    public String getName() {
        return "Fred";
    }

then the resulting code would be

    My name is Fred.

Pretty simple. The view helper functions may also return Hash and List objects. Details and examples can be found [here](https://github.com/spullara/mustache.java). As a rule of thumb though, try to keep the object types simple.

Note (June 2013): We'll soon add the ability to return XData directly to the template. This will allow the template to access XML and JSON data directly, which is particularly useful when displaying data returned by an XDS.





properties, rather than snippet params
- Must use XData.htmlString(value);

generate vs runtime

test data

config file

code inserters
- super().getCodeInserters
- don't define the view helper

page data

view helper
- getters/setters
- returning XData


Mustache variables
From the widget
TT session
view helper


## Links
http://mustache.github.io  
https://github.com/spullara/mustache.java  
http://mustache.github.io/mustache.5.html

