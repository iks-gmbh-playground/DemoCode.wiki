Import the content of [hoo-micro-services](https://github.com/iks-github/DemoCode/tree/master/HOroscopeOnlineService/democodeOrchestration/hoo-micro-services) as maven projects into a (preferrable empty) workspace of your IDE. For Eclipse this works that way (for more information see [[hoo-classic-monolith]]):

![importMicroservices-o.png](https://github.com/iks-github/DemoCode/blob/master/HOroscopeOnlineService/images/microservice/importMicroservices-o.png)

To run HOO as the micro services some preparation steps are necessary:

**Step 1:** Start your Tomcat.

**Step 2:** Assure that your Tomcat is running on port 8080 (HOO default port). If you want to adapt HOO to the port of your Tomcat, please use the Replace function of your IDE and replace all occurrences of 8080 (21 times) by your Tomcat's port number.

**Step 3:** Build the HOO sources.

![importMicroservices-o.png](https://github.com/iks-github/DemoCode/blob/master/HOroscopeOnlineService/images/microservice/importMicroservices-o.png)

**Step 4:** Adapt the path to your Tomcat directory in the HOO batch files.

![setTomcatLocation.png](https://github.com/iks-github/DemoCode/blob/master/HOroscopeOnlineService/images/microservice/setTomcatLocation.png)

**Step 5:** Deploy the micro services built in step 3.

![deployMicroservices.png](https://github.com/iks-github/DemoCode/blob/master/HOroscopeOnlineService/images/microservice/deployMicroservices.png)

**Step 6:** Execute the HOO-service by running the system test via JUnit:

![runSystemtestMicroservices.png](https://github.com/iks-github/DemoCode/blob/master/HOroscopeOnlineService/images/microservice/runSystemtestMicroservices.png)