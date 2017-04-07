This application consists of some few lines implementing of [[LunchService Business Logic]] to provide a simple business domain to be tested by the BDD-Tool [JGiven](http://jgiven.org/). Thus, the important code here is the test code that demonstrates the use of JGiven and writing maintainable and understandable test code. 

The business logic is tested by five test classes, four testing a positive scenario but with differing means, one testing a negative scenario:

**ExcellentLunchIntegration_0_Test** Classic testing without JGiven.

**ExcellentLunchIntegration_1_Test** Testing with a minimum of JGiven features.

**ExcellentLunchIntegration_2_Test** Testing with a standard set of JGiven features.

**ExcellentLunchIntegration_3_Test** Testing with an extended set of JGiven features.

**PoorLunchIntegration_3_Test** Testing with an extended set of JGiven features, but a negative scenario.

You can import the [LunchService code](https://github.com/iks-github/DemoCode/tree/master/LunchService) as maven project into a workspace of your IDE. Please consider the [[recommended prerequisites]]. Having imported the sources and run the unit tests, please study the generated reports. There is one report generated as console output and another one with the same information as json files in jgiven-report director:

![JGivenReports.png](https://github.com/iks-github/DemoCode/blob/master/_documentation/LunchServiceDocs/JGivenReports.png)

