This repository contains various implemenentations of the HOO-service. All these implementations belong to the ebook "Applied Modularity" and demonstrate different frameworks, concepts and approaches how modular software can be achieved. The business logic is expained in the ebook and ignored here. You can import the different implementations into your IDE in order to study the code and to run the HOO application. To do so follow the links:
- [[hoo-classic-monolith]]: one big jar file without modules
- [[hoo-pseudo-modular-monolith]]: modules made of permeable jar-files
- [[hoo-open-domain-dependency-management]]: true modular monolith
- [[hoo-osgi]]: Eclipse RCP plugins based on Equinox
- [[hoo-micro-services]]: system of services communicating via REST/Jersey/XML
- [[hoo-java9modules]]: Java Platform Module System

The HOO-implementations are grouped into orchestration implementations and choreography implementations. For the first groups you can find implementations for the following modularity approaches:
- classic monolith
- pseudo modular monolith
- true modular monolith (with ODDM)
- modularized by OSGi 
- modularized by OSGi by micro services architecture
- modularized by Java9 modules

Choreography design cannot be realized by all modularity approaches. This repository contains four HOO-implementations: 
- micro services architecture
- ODDM
- OSGi (rudimentary)
- combination of ODDM with Java9 modules

The difference of choreography and orchestration as well as the difference between the approaches are explained in detail in the ebook mentioned above. To have one of the implementations runnable in your IDE follow the instructions of the links above.
