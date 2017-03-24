**HelloWorldService**

Actually, this service is more than a simple Hello World programm. It is made of 10 maven projects that demonstrate the Sustainable Service Design and illustrates how REST/XML services and SOAP services could be wired within a micro service architecture.

These are the maven projects and their purpose:

**a) _HelloWorldServiceParent**
Used to compile, build and deploy all services.  

**b) 0_HelloWorldServiceApi**
Defines the interface of the HelloWorldService in an abstract, technology independent way.  

**c) 1_HelloWorldServiceApiUtils
Utility implemention specific to the API and optionally available for convencience methods for standard functionality.

**d) 2_HelloWorldSmallTalkCommentProvider**
SOAP service used from the HelloWorldService for the StartSmallTalk functionality.

**e) 3_HelloWorldServiceImpl**
Implementation of the HelloWorldService based on the API. 

**f) 4_HelloWorldServiceSoap**
SOAP specific implementation of the HelloWorldService using the API and the IMPL module.

**g) 5_HelloWorldServiceRest**
REST specific implementation of the HelloWorldService using the API and the IMPL module.

**h) 6_SmallTalkCommentSoapService**
SOAP service used from the HelloWorldService for the StartSmallTalk functionality.

**i) 7_HelloWorldServiceJavaClient**
Implements a Java API to programmatically call both the HelloWorldRestService and the HelloWorldSoapService.

**j) 8_HelloWorldTestExec**
Implements JUnit system tests that depend on a running TomCat on which the HelloWorldSoapService, the HelloWorldRestService and the SmallTalkCommentSoapService is deployt.

**k) 9_HelloWorldWebClient**
Implements a web client, to call the available services by a simple user interface.

