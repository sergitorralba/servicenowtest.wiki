# My tests for [Gurukula](https://github.com/PA-Reporting/staff) 

## Introduction
I have created a test suite for the different aspects explained in the requirements.
* The application is used to maintain Branches and Staff information (can be seen from Entities Menu). 
* You can view, edit, delete and query both Staff and Branches. 
* Further, Pagination is enabled when viewing the Staff/Branch. 
* The logged in account information can be viewed/edited from the Account Menu. 
* Login/Logout as existing user
* Register a new User

I have used Selenium Webdriver with C# because is the way that I am using more recently but it is easy to port them to other languages like Java.
**The tests that I have created are not meant to be taken as a full test plan. There are many things missing. It is just to show what can I do with Selenium**

## How to run
It is a test library class. To run the test should be enough to load the project in Visual Studio, then from the menu TEST ->Run-> all tests

## Project structure
![Project structure](https://github.com/sergitorralba/servicenowtest/blob/master/Wiki%20Images/projectStructure.png)

I have structured the project this way:
* In the **Pages** folder you can find the abstraction layer that page object pattern provides. That helps because any structural change will not affect the tests should only affect those files.
* In the **Tests** folder you can find the different tests I have used a partial class so I can split the tests in different files grouping them by the part of the page that they are testing.
* In the **Tools** folder you can find some functions that are not directly related to the pages but help on the tests like the functions that waits until the page is loaded, or a random string generator to create random names.

**Another consideration, no test require a previous test to be run all are self contained**

## Tests 

![Test Results](https://github.com/sergitorralba/servicenowtest/blob/master/Wiki%20Images/testResults.png)

The tests are divided in different groups depending on the part that they are testing.
There is one test failing, it is the one to register a new user.
![Failed Test info](https://github.com/sergitorralba/servicenowtest/blob/master/Wiki%20Images/failedTest.png)
The issue is that a assertion fails due to an error on the registration process.
![The issue](https://github.com/sergitorralba/servicenowtest/blob/master/Wiki%20Images/16-03-16-13-12-08-79-FirefoxTests-testRegisterUser.jpg)