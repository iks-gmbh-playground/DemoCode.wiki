These are the maven projects and their purpose:

**_HelloWorldServiceParent**
Used to compile, build and deploy all services.  

**0_HelloWorldServiceApi**
Defines the interface of the HelloWorldService in an abstract, technology independent way.  

**1_HelloWorldServiceApiUtils**
Utility implemention specific to the API and optionally available for convencience methods for standard functionality.

**2_HelloWorldSmallTalkCommentProvider**
Provides one type of small talk comment. This component is released as jar-file which is referenced at compile time from the HelloWorldServiceImpl and deployed in the HelloWorldServiceSoap.war and the HelloWorldServiceRest.war.

**3_HelloWorldServiceImpl**
Implementation of the HelloWorldService based on the API. 

**4_HelloWorldServiceSoap**
SOAP specific implementation of the HelloWorldService using API, ApiUtils, IMPL and the HelloWorldSmallTalkCommentProvider module.

**5_HelloWorldServiceRest**
REST specific implementation of the HelloWorldService using API, ApiUtils, IMPL and the HelloWorldSmallTalkCommentProvider module.

**6_SmallTalkCommentSoapService**
Provides another type of small talk comment. This component is released as war-file and deployed independently on the TomCat. It is referenced at runtime time from the HelloWorldServiceImpl.

SOAP service used from the HelloWorldService for the StartSmallTalk functionality.

**7_HelloWorldServiceJavaClient**
Implements a Java API to programmatically call both the HelloWorldRestService and the HelloWorldSoapService. It is used in the 8_HelloWorldTestExec and the 9_HelloWorldWebClient project.

**8_HelloWorldTestExec**
Implements JUnit system tests that depend on a running TomCat on which the HelloWorldSoapService, the HelloWorldRestService and the SmallTalkCommentSoapService is deployed. It also contains integration tests to test not the whole system, but only specific interaction of two services. It also contains a suite that collects the class-level-unit-test from the other modules.

**9_HelloWorldWebClient**
Implements a web client, to call the available services by a simple user interface.
