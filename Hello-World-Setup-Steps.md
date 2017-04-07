Import the [Hello World sources](https://github.com/iks-github/DemoCode/tree/master/HelloWorldWebService) as maven projects in your IDE. At best, use a new empty workspace in your IDE. For that purpose please consider the [[recommended prerequisites]]. 

**Step 1:** Start your Tomcat and adapt the path to your Tomcat location in the HelloWorldSources:

![HelloWorldServiceSetTomcatDir.png](https://github.com/iks-github/DemoCode/blob/master/_documentation/HelloWorldServiceDocs/HelloWorldServiceSetTomcatDir.png)

If your TomCat is not running on port 8080 you have to replace all 20 occurrences of '8080' in the HelloWorld-sources by the correct port number. Luckily, using the search-replace-function of your IDE this is very easy to do.

**Step 2:** Build and deploy the sources:

![HelloWorldServicebuildAndDeploy.png](https://github.com/iks-github/DemoCode/blob/master/_documentation/HelloWorldServiceDocs/HelloWorldServicebuildAndDeploy.png)

**Step 3:** Add all projects with test classes to the classpath of test project:

![HelloWorldAddTestProjectsToClasspath.png](https://github.com/iks-github/DemoCode/blob/master/_documentation/HelloWorldServiceDocs/HelloWorldAddTestProjectsToClasspath.png)

**Step 4:** Execute the system by running the unit, integration and system tests:

![HelloWorldStartJUnitTests.png](https://github.com/iks-github/DemoCode/blob/master/_documentation/HelloWorldServiceDocs/HelloWorldStartJUnitTests.png)


