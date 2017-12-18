# JENA (not the German city in my home state)

## General information and installation

JENA is a [Triple-store-DB](./Triple-Store-DB), using [RDF](./RDF)

[Documentation](http://jena.apache.org/documentation/tools/)

### Use that DB with Docker and IntelliJ

https://docs.google.com/document/d/1y1eKsilYeaYx2vqt49aBcpe-suaiRsX7CfZGFGEjZVg/edit?usp=sharing

#### Issue of lost data after restart (Volume Binding)

When you start JENA container; The data set of triples being loaded needs to be persistent even after terminating the container. For that:

1.Enable the option called _persistent when uploading the dataset to Apache Jena Fuseki._
1.In the IDE you can change the volume binding location to a particular location in host computer where the Dataset 
  file will be saved in the mentioned specified location and will be reloaded when the container is started.

## Components

### TDB

TDB is a component of Jena for RDF storage and query. TDB can be used as a high-performance RDF store on a single machine.

### Apache Jena Fuseki:

Apache Jena Fuseki is a SPARQL server. It can run as an operating system service, as a Java web application (WAR file), and as a standalone server. It provides security (using Apache Shiro) and has a "user interface" for server monitoring and administration.

See the specific example of a triple-Store-DB: [JENA](./JEN A)

