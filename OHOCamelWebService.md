The *OHOCamelWebService* generates a funny litte horoscope for tomorrow. Its mainly based only on gender and birthday. 

This demo application demonstrates
1. [[the usage of Apache Camel]] (dynamically constructing a processing pipeline based on *Camel Routes* and *Camel Processors*)
2. the special architecture pattern [[BL2CD]] (outsourcing of business logic from hard coded java code to Groovy scripts as "configuration data")

The *OHOCamelWebService* consists of the following two components:

![](https://raw.githubusercontent.com/iks-github/DemoCode/master/OHOCamelWebService/docu/images/ComponentDiagram.png)

Running *OHOCamelWebService* depends on the file managing system [Fileman](https://github.com/iks-github/Fileman/wiki). Technically speaking, *OHOCamelWebService* and *Fileman* are designed and built in the same way. This is why you can use the [installation instructions](https://github.com/iks-github/Fileman/wiki/How-to-set-it-up-%28Developer-Guide%29) of *Fileman* to setup the *OHOCamelWebService*. The *OHOCamelWebService* has not database, so this part of the installation guide can be ignored. After starting the application, *OHOCamelWebService* is avaiable under "http://localhost:10002/oho/".