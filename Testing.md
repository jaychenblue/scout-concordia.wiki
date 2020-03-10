For this project, several levels of testing will be done.
The types of tests we will do are the following:
* Unit testing
* Integration testing
* System testing
* Code coverage
* Acceptance testing

These tests will allow us to discover bugs. Each bug will have a report. Please refer to the [Finding and reporting bugs](https://github.com/jaychenblue/scout-concordia/wiki/Finding-and-reporting-bugs) page. 

## Unit testing

Unit tests will be written using JUnit and will test individual methods of every class. Note that not all methods contain logic that can be tested.

In general, you can safely ignore methods that match the follow criteria:

* The method is void, i.e. it does not return anything
* The method only consists of API calls
* The method does not contain any logic
* The method is private

_**Unit tests should only cover methods that are public.**_ Private and protected methods can be safely ignored because they are considered implementation details and should work correctly in conjunction with calls to public methods.

## System testing

System tests will be automated using Espresso. It involves interacting with the user interface once. After that, Espresso will automatically generate the code which can be run again later to ensure that new features do not break the user experience.