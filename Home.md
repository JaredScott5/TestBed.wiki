Welcome to the TestBed wiki!
***


This wiki contains all you need to know to understand the purpose behind the TestBed project as well as the tools used, implemented frameworks, various documentation and diagrams, and much more.


***
**Purpose Behind TestBed**
***
TestBed is a Continuous Integration project to simulate a modern development workflow found in many programming environments. Continuous integration allows automation of various tasks such as testing, checking for proper code 'grammar' and formatting, etc to allow software developers more time to add to the repository and less time working on repetitive tasks.
Automated testing is performed using a combination of Jenkins, JUnit testing, and shell scripts. 
The source code itself is analyzed through SonarQube to make sure that comments, API, complexity, and so forth falls within acceptable parameters.
***
**Software's Purpose**
***
While continuous integration is the goal of TestBed, the software that is being integrated has a purpose of its own. Simulating the events between a client, business, and server, TestBed allows 'customers' to perform purchases of items, which, in turn, creates an invoice for the transaction and delivery of said item to be completed. This involves making sure that the customer is already within a database, the item he or she desires is available in the database, and then creating a new invoice which will also be stored in the database.