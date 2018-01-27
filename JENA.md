# JENA (not the German city in my home state)

## General information and installation

JENA is a [Triple-store-DB](./Triple-Store-DB), using [RDF](./RDF)

[Documentation](http://jena.apache.org/documentation/tools/)

### Use that DB with Docker and IntelliJ

Follow documentation https://hub.docker.com/r/stain/jena-fuseki/ if needed


NOTE: PLEASE USE TERMINAL IN IntelliJ (you can see the log and env variables as well and can edit if needed)

Pull JENA FUSEKI docker image : docker pull stain/jena-fuseki

Execute the command (for those with ssd)
docker run -d --name fuseki -p 3030:3030 -v /ssd/data/fuseki:/fuseki -e ADMIN_PASSWORD=pw123 -e JVM_ARGS=-Xmx2g -it stain/jena-fuseki 

Execute the command** (for those with hard-drive) #expect waleed to try this and tell the results
docker run -d --name fuseki -p 3030:3030 -e ADMIN_PASSWORD=pw123 -e JVM_ARGS=-Xmx2g --volumes-from fuseki-data stain/jena-fuseki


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