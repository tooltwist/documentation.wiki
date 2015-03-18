[Mustache](http://mustache.github.io) is a templating language that can be used as an alternative to replace ToolTwist's traditional snippets. It provides two important differences:

* There are no snippet variables passed to the template. All variables used within the template must be provided by a ViewHelper class (previously called a Production Helper).

* Mustache provides _logic-less_ templating. In other words, there is no equivalent of the `<% ... %>` found in JSPs. There is the ability for looping, and conditional insertion of code, but it must be based upon values of a variable provided by the ViewHelper.

* We can test a Mustache template without code by passing a JSON object to supply the data.

The advantage of the Mustache approach is that all logic gets pushed up into the ViewHelper class, rather than being split between the Widget class, a production helper class, and the snippet. This simplifies development, but also allows the programming work and the web design work to be carried out independently.

Production helpers are now called "view helpers", but their functionality and purpose remains the same. This name is more consistent with Mustache, and more correctly represents the _View_ part of the MVC and similar application models.

Another advantage of Mustache is that it is language agnostic:
- The generated code in HTML/CSS/Javascript, without any embedded Java logic, and this will allow ToolTwist to generate to non-Java environments (e.g. Node.js).
- Mustache template engines are available in many languages, including Javascript, meaning that we can also use Mustache to generate code from within the browser.


Before reading further, it's probably best to become familiar with Mustache template syntax [here](http://mustache.github.io/mustache.5.html). It only takes a few minutes.

## Create a simple widget using Mustache
In the Designer, select _File->New..._ and select the _Mustache Widget_ option.

The `template.mustache` file can be edited as a regular HTML file containing Mustache variables.

The files `cssHeader.css` and `jsHeader.js` contain CSS and Javascript to be included in the generated page, and `input.json` contains mock data that will be fed into the template when the widget is displayed in the Designer.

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

## Using a ViewHelper
If your tempate requires any variables - whether it be related to data access, parameters from the widget, or the result of some sort of screen logic - then you will need to create a view helper class. This is created in exactly the same manner as any other class that extends tooltwist.wbd.ViewHelper (or tooltwist.wbd.ProductionHelper).

The view helper passes values to the template via standard getter functions. For example, if the template is:

    My name is {{name}}.

and the ViewHelper has this method:

    public String getName() {
        return "Fred";
    }

then the resulting code would be

    My name is Fred.

Pretty simple. The view helper functions may also return Hash and List objects. Details and examples can be found [here](https://github.com/spullara/mustache.java). As a rule of thumb though, try to keep the object types simple.

## Generate, Runtime and Browser templates
The Mustache template has the ability to be used on three different occasions.

* Variables using the default delimiters {{ and }} are used when the page is accessed by a user.

* Variables surrounded by [[ and ]] are used at the time the page is _generated_.

* Variables surrounded by << and >> are ignored, so pass unaffected through to the browser, where they can be used as client-side Mustache templates.


## Other Topics

[[Adding Drop areas to Mustache widgets]]  
[[Creating Page templates with Mustache]]  
[[Creating One-Off pages with Mustache]]  



## To be completed...

code inserters
- super().getCodeInserters
- don't define the view helper

page data

Mustache variables
From the widget
TT session
view helper


## Links
http://mustache.github.io  
https://github.com/spullara/mustache.java  
http://mustache.github.io/mustache.5.html

