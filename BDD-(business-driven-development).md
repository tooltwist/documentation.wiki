_Business Driven Development_ is where test cases are written in plain English (or any other language). A convention is followed, allowing the individual tests to be recognised.

The objective is to test the various _features_ of the product under development, and this can done by specifying various _scenarios_ that need to be tested. For example:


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

This syntax for formatting is called _Gherkin_, and is supported by various testing tool including the Tool we use, ___Cucumber___.


