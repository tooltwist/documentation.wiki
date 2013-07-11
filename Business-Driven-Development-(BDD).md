_Business Driven Development_ is where test cases are written in plain English (or any other language). A specific convention named _Gherkin_ is followed, where the use of specific keywords allow the individual tests to be recognised.

In BDD, the objective is to test the various _features_ of the product under development, and this can done by specifying various _scenarios_ that need to be tested. For example:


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


