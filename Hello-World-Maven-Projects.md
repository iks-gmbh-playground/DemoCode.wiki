These are the maven projects and their purposes:

**HelloWorldJavaClient**
Implements a Java API to programmatically call both the HelloWorldRestService and the HelloWorldSoapService. It is used in the HelloWorldTestExec and the HelloWorldWebClient project.

**HelloWorldServiceApi**
Defines the interface of the HelloWorldService in an abstract, technology independent way.  

**HelloWorldServiceApiUtils**
Utility implemention specific to the API and optionally available for convencience methods for standard functionality (such as validation).

**HelloWorldServiceImpl**
Implementation of the HelloWorldService based on the HelloWorldServiceApi. 

**HelloWorldServiceParent**
Used to compile, build and deploy all services.  

**HelloWorldServiceRest**
REST specific implementation of the HelloWorldService using HelloWorldServiceApi, HelloWorldServiceApiUtils, HelloWorldServiceImpl and the HelloWorldSmallTalkCommentProvider module.

**HelloWorldServiceSoap**
SOAP specific implementation of the HelloWorldService using HelloWorldServiceApi, HelloWorldServiceApiUtils, HelloWorldServiceImpl and the HelloWorldSmallTalkCommentProvider module.

**HelloWorldSmallTalkCommentProvider**
Provides one type of small talk comment. This component is released as jar-file which is referenced at compile time from the HelloWorldServiceImpl and deployed in the HelloWorldServiceSoap.war and the HelloWorldServiceRest.war.

**HelloWorldTestExec**
Implements JUnit system tests that depend on a running TomCat on which the HelloWorldSoapService, the HelloWorldRestService and the SmallTalkCommentSoapService is deployed. It also contains integration tests to test not the whole system, but only specific interaction of two services. It also contains a suite that collects the class-level-unit-test from the other modules.

**HelloWorldWebClient**
Implements a web client, to call the four available service methods of the HelloWorldService by a simple user interface.

**SmallTalkCommentSoapService**
Provides another type of small talk comment. This component is released as war-file and deployed independently on the TomCat. It is referenced at runtime time from the HelloWorldServiceImpl. 


