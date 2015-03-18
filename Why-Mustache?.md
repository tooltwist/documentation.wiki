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

