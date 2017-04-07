_What is the test pyramide?_

In quality assurance the **test pyramide** is a well-known concept. It contains of three levels: the base level responsible for a large test coverage, but little test depth (the width of the pyramide on ground level), the top level responsible for the a large test depth through all the software layers and the intermediary level that follows a mixed strategy (medium test coverage and depth).

---

_What do the layers of the test pyramide consist of?_

The **base level** of the pyramide is made of classical unit tests. Each tests only a small bunch of lines of code but in some, they cover most code lines. These tests I like to call **class-level** because they typically test a part of a single class under test, the whole class or whole class plus a few other referenced classes. Most important for class-level tests is, that they must not reference classes of other projects. Their scope is to test only classes of the own maven project. Are other classes needed (except third party library classes), those dependencies have to be mocked. There must be no class references across project/module/service boundary.

The **intermediary level** represent typical integration tests. Most typical a high level method in one project (module or service) is called which uses the functionality of another one. These tests are supposed to have cross boundary references. Two very different alternatives exist of these tests. First, the high level methods of modules/services are called on a running system or only on the compiled source code. The first alternative are like class-level tests with cross boundary references, the second one like sytsem-level tests. Anyway, the scope of these level is the interaction of two or more modules/services, so we can assign these tests to **module or service level**.

The **top level** tests represent typical system or end-to-end tests they try to use functionality of as many modules/services as possible. This causes the large test depth of these **system level** tests which always need a running system. For micro services in this HelloWorld example this means that a Tomcat with deployed services must be accessible during test runtime.

---

_How are those layers implemented in the HelloWorld micro services?_

The **class level** tests are implemented in the src/test/java folder of the corresponding maven project and found automatically by JUnit due the naming convention of the Test-suffix in test class names. The HelloWorldTestExec project contains the suite _ClassLevelTestSuite_ that collects all those class level tests of all maven projects on the class path and allows to execute them.

The **component level** tests (module or service integration tests) are implemented in the HelloWorldTestExec project with the test classes _SayHelloIntegrationTest_, _SmallTalkCommentIntegrationVariant1Test_ and _SmallTalkCommentIntegrationVariant2Test_. They can executed together by running the _ComponentLevelTestSuite_. The SmallTalkCommentIntegrationVariant1Test calls the HelloWorldServiceSoap by class reference. The HelloWorldServiceSoap calls the SmallTalkCommentSoapService via URI call which requires a running Tomcat. In contrast, this is not the case in the SmallTalkCommentIntegrationVariant2Test because the SmallTalkCommentSoapService is mocked by SmallTalkCommentSoapServiceWrapper that calls the SmallTalkCommentSoap by class reference.

The **system level** tests are implemented in the class _SystemLevelTests_. They need, of course, a running Tomcat where the SmallTalkCommentSoapService and the HelloWorldServiceSoap is deployed and accessible. Here the full HelloWorld functionality is tested in full depth.

---

_Component level tests: class references or URI calls?_

Both approaches have the following (dis-)advantages:

**Use of class references for component level tests:**

**+** No runtime environment (Tomcat, Application Server) needed for test execution 

**+** Better performance, quicker test execution

**-** Some problems won't occur because they are specific for the runtime environment

**-** Can be troublesome to implement because URI calls have to be bypassed or mocked

**Use of URI calls for component level tests:**

**+** Very similar to system tests, more problems will be detected before running system tests

**+** Easier to implement (no mocks / bypasses necessary)

**-** Setting up runtime environment may by expensive

**-** Automatic deployment of the build artefacts may by expensive

**-** Automatic test execution may be more instable

**-** Slower test execution

**Advice:**

If automatic system tests exist (e.g. after each nightly build) the advantage of detecting runtime environment problems in component level tests is only small. If the developers are able to implement component level tests based on class reference without too much additional effort, this variant should be appreciated.