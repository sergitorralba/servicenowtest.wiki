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

The tests all follow the same structure:
* Given: Prerequisites
* When: Action performed
* Then: Checks and assertions

The tests are divided in different groups depending on the part that they are testing.

### Welcome Page
* _testLinkToRegistration_: Checks that the link to the Registration page works
* _testLinkToLogin_: Checks that the link to the Login page works
* _testLinkToLoginFromDropdown_: Checks that the link to the Login from the dropdown page works

### Login
* _testLoginWithNonValidCredentials_: Checks that without a valid set of credentials the user cannot login
* _testLoginWithValidCredentials_: Checks that with a valid set of credentials the user cann login
* _testLogOut_: Checks that the when the user clicks on the logout it is really logged out

### Branches 
**(as all are self contained, all the tests create a branch to be sure that there is something to modify or delete)**
* _testAddNewBranch_: Adds a new branch (with a random name and code so it can be run as many times as wanted)
* __testAddModifyBranch: Adds a new branch and modifies it, also asserts that searching for the old name does not provide a result on the search.
* _testAddBranchAndDeleteBranch_: Adds a new branch and deletes it, also asserts that searching for the deleted one does not provide a result on the search.

### Staff 
**(as all are self contained, all the tests create a staff to be sure that there is something to modify or delete)**
* _testAddNewStaff_: Adds a new staff (with a random name and code so it can be run as many times as wanted)
* _testAddModifyStaff_: Adds a new staff and modifies it, also asserts that searching for the old name does not provide a result on the search.
* _testAddStaffAndDeleteStaff_: Adds a new staff and deletes it, also asserts that searching for the deleted one does not provide a result on the search.

### Registration
* _testRegisterButtonNotEnabled_: Checks if the user does not fill completely the form the register button is not enabled
* _testForgetPasswordLink_: Checks if the link for the forget password is working properly
* _testRegisterUser_: Checks if the registration works properly (and it's not!)

![Failed Test info](https://github.com/sergitorralba/servicenowtest/blob/master/Wiki%20Images/failedTest.png)
The issue is that a assertion fails due to an error on the registration process.
![The issue](https://github.com/sergitorralba/servicenowtest/blob/master/Wiki%20Images/16-03-16-13-12-08-79-FirefoxTests-testRegisterUser.jpg)