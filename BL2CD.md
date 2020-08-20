# Business Logic to Configuration Data
This is the fundamental idea of the archtitectural pattern here called BL2CD. The main business logic of the *OhoCamelWebService* is implemented as Groovy scripts. The service only knows the script name and the file hosting system [Fileman](https://github.com/iks-github/Fileman/wiki). From there all necessary Groovy scripts are fetched and combined dynamically to one final script. This is executed by Camel in an Groovy Runtime which is embedded in the JVM of the *OhoCamelWebService* backend.

![](https://raw.githubusercontent.com/iks-github/DemoCode/master/OHOCamelWebService/docu/images/BigPicture.PNG)

In more detail, the process of generating a horoscope looks that way:

![](https://raw.githubusercontent.com/iks-github/DemoCode/master/OHOCamelWebService/docu/images/RuntimeDiagram.PNG)
