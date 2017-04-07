At first, you need a new empty workspace in your IDE. This workspace is called HOO-workspace. For that purpose please consider the [[recommended prerequisites]]. 

Import the content of [hoo-classic-monolith-o](https://github.com/iks-github/DemoCode/tree/master/HOroscopeOnlineService/orchestration/hoo-classic-monolith-o) into the HOO-workspace of your IDE. For Eclipse this works that way:

**Step 1:**

![import.png](https://github.com/iks-github/DemoCode/blob/master/_documentation/HOO_Docs/import.png)
  
**Step 2:**

![mavenImport.png](https://github.com/iks-github/DemoCode/blob/master/_documentation/HOO_Docs/mavenImport.png)

**Step 3:**

![importClassicMonolith-o.png](https://github.com/iks-github/DemoCode/blob/master/_documentation/HOO_Docs/classicMonolith/importClassicMonolith-o.png)

Now you can execute the HOO-service by running the system test via JUnit:

![runSystemtestClassicMonolith.png](https://github.com/iks-github/DemoCode/blob/master/HOroscopeOnlineService/images/classicMonolith/runSystemtestClassicMonolith.png)

In case the sources do not compile correctly after import, please apply menu "Project - Clean". Alternatively, click right on the corresponding project and in the pull down menu apply "Maven - Update Project".