Business Driven Development, or BDD is a software development process where:

1. business requirements are written in plain English (or any other language)  
2. these requirements are used to create tests  
3. software is written to pass those tests  

The objective is that software is built to meet specific business objectives, and in this way it ties in nicely with Agile development. If you aren't familiar with BDD, I recommend reading [Specification by Example - A love story](http://watirmelon.files.wordpress.com/2011/05/specificationbyexamplealovestory1.pdf) before reading on.

We use a tool named Cucumber, or more specifically cucumber.js, which supports Behaviour Driven Development. A convention named _Gherkin_ is followed, where the use of specific keywords are used to define the business requirements. The objective is to test the various _features_ of the product under development, and this can done by specifying various _scenarios_ that need to be tested for each feature. For example:


    Feature: Testing the shopping cart
            In order to take orders
            As an external application calling TEA
            I want to be able to manipulate the shopping cart
    
            Scenario: Creating a new shopping cart
                    Given a clean database
                    When I call the web service to create a new shopping cart
                    Then the shopping cart should be in the database
    
            Scenario: Adding to the shopping cart
                    Given the shopping cart from the previous scenario
                    When I add 2 of product 63 to the shopping cart
                    Then the shopping cart should contain 2 of product 63

This _Gherkin_ syntax is supported by various testing tool including the Tool we use, ___Cucumber___. In most cases we use _cucumber.js_, a Javascript implementation of Cucumber. In these test definitions, the format is always the same:  _Given... When I... Then..._ A few other keywords are available (e.g. "And") which are explained [here](http://docs.behat.org/guides/1.gherkin.html).

Cucumber obviously does not magically understand how to read English and perform the required tests, so how do these plain text descriptions get used? Well, the idea is that once the test have been written, developers then write the test cases to implement those test cases. They do this by writing _Steps_ that pattern match against the descriptions. The following, very cut down example, is written in Javascript, which cucumber.js runs using Node.js. Note that the _Given_, _When_, and _Then_ clauses match the test description above.

        ...
        this.Given(/^a clean database$/, function(callback) {

                // Clear existing records from the database
                ...
                callback(); // Pass control back to Cucumber
        });

        this.When(/^I call the web service to create a new shopping cart$/, function(callback) {

                // Call the web service
                ...
                callback();
        });

        this.Then(/^the shopping cart should be in the database$/, function(callback) {

                // Check for the cart the database
                ...
                if (cart_can_not_be_found) {
                        return callback.fail(new Error("Cart not found in REDIS: " + cartId));
                }
                callback();
        });

### Links about BDD

http://en.wikipedia.org/wiki/Behavior_driven_development

Another backgrounder can be found at https://github.com/cucumber/cucumber/wiki/Cucumber-Backgrounder.

Another good link is http://cukes.info.

This example may be of interest, but don't get led astray by the Ruby on Rails: https://github.com/jbpros/cucumber-js-example  



## Cucumber.js

In ToolTwist projects, we set up cucumber.js with the following directory structure:


    tests
      |
      +-- features
           +-- shoppingCart.feature
           |
           +-- step_definitions
           |     +-- shoppingCartStepDef.js
           |
           +-- support
                +-- world.js


### Links about Cucumber.js

A great guide for getting started with Cucumber.js - http://transitioning.to/2012/01/cucumber-and-js-getting-started-with-cucumber-js/  

Website for cucumber.js - https://github.com/cucumber/cucumber-js  
