This implementation is based on Java9. Therefore, you need a JDK 9 (see http://jdk.java.net/9/) and at least Eclipse Oxygen2 (or higher, see https://www.eclipse.org/downloads).

Import the content of [hoo-java9modules-tight-coupling-o](https://github.com/iks-github/DemoCode/tree/master/HOroscopeOnlineService/orchestration/hoo-java9modules-tight-coupling-o) or [hoo-java9modules-loose-coupling-o](https://github.com/iks-github/DemoCode/tree/master/HOroscopeOnlineService/orchestration/hoo-java9modules-loose-coupling-o) into the HOO-workspace of your IDE. Unfortunately, the integration of Java 9 in the IDEs, Maven and JUnit is not yet available. As a workaround, import the java9modules code as **simple projects**. For Eclipse this works that way (for more information see [[hoo-classic-monolith]]):

**Step 1:** Open new project wizard.

![newGeneralProject1.png](https://github.com/iks-github/DemoCode/blob/master/_documentation/HOO_Docs/java9modules/newGeneralProject1.png)

**Step 2:** Create an empty simple project.

![newGeneralProject2.png](https://github.com/iks-github/DemoCode/blob/master/_documentation/HOO_Docs/java9modules/newGeneralProject2.png)

**Step 3:** Enter name **hoo-java9modules-tight-coupling-o** or **hoo-java9modules-loose-coupling-o**.

![newGeneralProject3.png](https://github.com/iks-github/DemoCode/blob/master/_documentation/HOO_Docs/java9modules/newGeneralProject3.png)

**Step 4:** Open the import wizard.

![importGeneralProject1.png](https://github.com/iks-github/DemoCode/blob/master/_documentation/HOO_Docs/java9modules/importGeneralProject1.png)

**Step 5:** Select the sources to import.

![importGeneralProject2.png](https://github.com/iks-github/DemoCode/blob/master/_documentation/HOO_Docs/java9modules/importGeneralProject2.png)

**Step 6:** Apapt path to your Java9 installation in the compileWithJava9 batch file.

![setJavaPath.png](https://github.com/iks-github/DemoCode/blob/master/_documentation/HOO_Docs/java9modules/setJavaPath.png)

**Step 7:** Repeat step 6 for the execute-java9modules batch file.

The imported project already contain the compiled code in the bin directory. If you modify the source code you have to recompile it. Due to the missing IDE support a compile batch file exist that performs this job. You can execute it that way:

![compileJava9Modules.png](https://github.com/iks-github/DemoCode/blob/master/_documentation/HOO_Docs/java9modules/compileJava9Modules.png)

Now you can execute the HOO-Java9-modules that way:

![executeJava9Modules.png](https://github.com/iks-github/DemoCode/blob/master/_documentation/HOO_Docs/java9modules/executeJava9Modules.png)