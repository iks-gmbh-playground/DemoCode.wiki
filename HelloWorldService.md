This service is more than a simple Hello World programm. It is made of 11 maven projects and four deployable services that demonstrate the [Sustainable Service Design (SSD)](http://www.pleus.net/blog/?p=2546) and illustrates how REST/JAX-RS/XML services and SOAP services can be wired within a micro service architecture. In addition it demonstrates, how the four service methods can be tested by system, integration and class based JUnit tests. When interested in the testing challange see [[Testing strategy for micro services]].The basic idea of this HelloWorldService looks like that:
    
![HelloWorldServiceSystemDiagram.png](https://github.com/iks-github/DemoCode/blob/master/_documentation/HelloWorldServiceDocs/HelloWorldServiceSystemDiagram.png)
  
The SmallTalkService is one of two providers of small talk comments. Another provider of a small talk comment is found in the inside of the HelloWorldRest- and HelloWorldSoap-Service:

![HelloWorldServiceComponentDiagram.png](https://github.com/iks-github/DemoCode/blob/master/_documentation/HelloWorldServiceDocs/HelloWorldServiceComponentDiagram.png)

Note, that the 4 grey colored components are the same in both services. They are created once used twice with different transport layers. This is one of the basic ideas of the **SSD**.
  
Please have a look on the description of the [[Hello-World-Maven-Projects]]. To import and execute the code please follow the [[Hello-World Setup Steps]].
