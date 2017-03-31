This service is more than a simple Hello World programm. It is made of 11 maven projects and 4 deployable services that demonstrate the [Sustainable Service Design (SSD)](http://www.pleus.net/blog/?p=2546) and illustrates how REST/Jersey/XML services and SOAP services can be wired within a micro service architecture. The basic idea looks like that:
  
  
![](https://github.com/iks-github/DemoCode/blob/master/HelloWorldWebService/images/sustainableServiceDesign.png)
  
  
These are the maven projects and their purpose:

**_HelloWorldServiceParent**
Used to compile, build and deploy all services.  

**0_HelloWorldServiceApi**
Defines the interface of the HelloWorldService in an abstract, technology independent way.  

**1_HelloWorldServiceApiUtils**
Utility implemention specific to the API and optionally available for convencience methods for standard functionality.

**2_HelloWorldSmallTalkCommentProvider**
SOAP service used from the HelloWorldService for the StartSmallTalk functionality.

**3_HelloWorldServiceImpl**
Implementation of the HelloWorldService based on the API. 

**4_HelloWorldServiceSoap**
SOAP specific implementation of the HelloWorldService using the API and the IMPL module.

**5_HelloWorldServiceRest**
REST specific implementation of the HelloWorldService using the API and the IMPL module.

**6_SmallTalkCommentSoapService**
SOAP service used from the HelloWorldService for the StartSmallTalk functionality.

**7_HelloWorldServiceJavaClient**
Implements a Java API to programmatically call both the HelloWorldRestService and the HelloWorldSoapService.

**8_HelloWorldTestExec**
Implements JUnit system tests that depend on a running TomCat on which the HelloWorldSoapService, the HelloWorldRestService and the SmallTalkCommentSoapService is deployt.

**9_HelloWorldWebClient**
Implements a web client, to call the available services by a simple user interface.

