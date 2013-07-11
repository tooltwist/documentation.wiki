
Unit testing is where a specific piece of an application is being tested, independent of the rest of the application. The objective is to check that the various parts of an application work properly, before they are assembled and deployed.

In particular, unit tests should check errors and other conditions that may be difficult to replicate in the complete application. Forcing database errors, network errors, missing data, bad parameter combinations, etc, are relatively easy to do when creating unit tests, but very hard to replicate in a completed application.

Similarly, an application may contain multiple code paths, depending on various factors. Unit testing can check the various permutations work correctly, and exhaustively check hundreds or thousands of combinations of data. Such tests are unpractical to test by hand, or through a user interface.


## Unit testing Java programs

#### Non-typesafe languages
Languages such as Javascript are not "type safe". For example, with Java the parameters passed to every method are checked at compile time (or even earlier if you're using an IDE like Eclipse), and this prevents calling functions and methods with incorrect parameters. In Javascript however, you can write code to pass anything to a method, and you won't know there's a problem until an error occurs at runtime.

To avoid these problems being discovered in production, it's important to uncover these errors through careful unit testing, because there's limited checking available from the compiler.


## Unit testing Node.js programs
--