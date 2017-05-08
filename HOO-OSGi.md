This implementation is based on Eclipse plugins. Therefore, you need to run the IDE [Eclipse for RCP/Plug-in Developers](http://www.eclipse.org/downloads/packages/eclipse-rcp-and-rap-developers/neon3).

Import the content of [hoo-osgi-loose-coupling](https://github.com/iks-github/DemoCode/tree/master/HOroscopeOnlineService/orchestration/hoo-osgi-loose-coupling) or [hoo-osgi-tight-coupling](https://github.com/iks-github/DemoCode/tree/master/HOroscopeOnlineService/orchestration/hoo-osgi-tight-coupling) or [hoo-osgi-c](https://github.com/iks-github/DemoCode/tree/master/HOroscopeOnlineService/choreography/hoo-osgi-c) as **Plug-in** projects into the HOO-workspace of your IDE. For Eclipse this works that way (for more information see [[hoo-classic-monolith]]):

**Step 1:**

![importPlugins.png](https://github.com/iks-github/DemoCode/blob/master/_documentation/HOO_Docs/osgi/importPlugins.png)

**Step 2:** Please take care that you choose the options marked by the red color.

![importPlugins2.png](https://github.com/iks-github/DemoCode/blob/master/_documentation/HOO_Docs/osgi/importPlugins2.png)

**Step 3:** 

![importPlugins3.png](https://github.com/iks-github/DemoCode/blob/master/_documentation/HOO_Docs/osgi/importPlugins3.png)

Now you can execute the HOO-service by running the system test via JUnit:

![runSystemtestOSGI.png](https://github.com/iks-github/DemoCode/blob/master/_documentation/HOO_Docs/osgi/runSystemtestOSGI.png)