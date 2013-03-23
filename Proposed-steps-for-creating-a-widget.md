
![Widget Development Steps](https://raw.github.com/tooltwist/documentation/master/images/widgetDevelopmentSteps.png)

## Steps for creating a new widgets


1. **Cutout** - simple image, usually the result of a Slice and Dice.

2. **Static HTML** + **CSS**.

3. **Templated HTML** (mustache) + **Example data** (JSON).

4. HTML template + **Production helper** (logic) + Example data.

5. **Error handling** of bad data, exceptions, etc. May include **unit tests**.

6. **Documentation** (using Github wiki)

7. Signoff by creatives, programmers, QA, and store manager.

=====> Ready for Store


To use on a site, the final step is to map it onto an XDS data source (shim).

## Responsibility
1 to 3 - creatives  
4 to 6 - programmers  
Note however that close collaboration, and iterative design occurs from step 4 onwards.  

As a rule of thumb, the template and CSS files belong to creatives, and the production helper belongs to the programmers. Javascript sits somewhere in between, depending upon the nature of the project.

Note that it's important that the HTML template contains no active UI elements (e.g. links, mouseovers, etc) or Javascript, as these may interfere with the Designer.

--