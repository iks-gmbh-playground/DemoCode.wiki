The *OHOCamelWebService* generates a funny litte horoscope for tomorrow. Its mainly based only on gender and birthday. 

This demo application demonstrates
1. [[the usage of Apache Camel]] (dynamically constructing a processing pipeline based on *Camel Routes* and *Camel Processors*)
2. the special architecture pattern [[BL2CD]] (outsourcing of business logic from hard coded java code to Groovy scripts as "configuration data")

The *OHOCamelWebService* consists of the following two components:

![](https://raw.githubusercontent.com/iks-github/DemoCode/master/OHOCamelWebService/docu/images/ComponentDiagram.PNG)