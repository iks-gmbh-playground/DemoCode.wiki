## What is Camel?
Apache Camel is an integration framework, which implements all known Enterprise Integration Patterns in order to integrate different applications. 
See also [here](https://www.xtivia.com/apache-camel-an-integration-framework/).

![](https://raw.githubusercontent.com/iks-github/DemoCode/master/OHOCamelWebService/docu/images/CamelIntro.PNG)

Camel is frequently preferred for supporting much more technologies.
Camel and Spring also work well together.

## How does Camel work?
In Camel you construct processing pipelines made of Camel Routes and Camel Processors:

![](https://raw.githubusercontent.com/iks-github/DemoCode/master/OHOCamelWebService/docu/images/CamelRouting.PNG)

## What is Camel here used for?
The *OhoCamelWebService* uses Camel to dynamically build a GroovyScript as part of a Camel Route, to execute it in order to get the horoscope.

![](https://raw.githubusercontent.com/iks-github/DemoCode/master/OHOCamelWebService/docu/images/CamelOhoRouting.PNG)
