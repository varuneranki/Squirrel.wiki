# JENA (not the German city in my home state)

## General information and installation

JENA is a [Triple-store-DB](./Triple-Store-DB), using [RDF](./RDF)

[Documentation](http://jena.apache.org/documentation/tools/)

### Use that DB with Docker and IntelliJ

Follow documentation https://hub.docker.com/r/stain/jena-fuseki/ if needed

NOTE: PLEASE USE TERMINAL IN IntelliJ (you can see the log and env variables as well and can edit if needed)

Pull JENA FUSEKI docker image : docker pull stain/jena-fuseki

Execute the command (for those with ssd)
`docker run -d --name fuseki -p 3030:3030 -v /ssd/data/fuseki:/fuseki -e ADMIN_PASSWORD=pw123 -e JVM_ARGS=-Xmx2g -it stain/jena-fuseki` 

Execute the command (for those with hard-drive) _expect waleed to try this and tell the results_
`docker run -d --name fuseki -p 3030:3030 -e ADMIN_PASSWORD=pw123 -e JVM_ARGS=-Xmx2g --volumes-from fuseki-data stain/jena-fuseki.`

![](https://lh6.googleusercontent.com/sUCctrM70GWOSsK6b9Ls-ysNoKLwaictfYvdRUQnxkArUETUQADPxcj-rZ8-TJNEwQLbMcae3-pg4HbZCW_dI1ZE7-fWz2rnQAt7r1nplsEkqHFraFeLx5jbAcnKHw-JoeV7DnlO)

````sh
-d --name fuseki 		container name is assigned to fuseki 3030:3030 
 			        container port is at 3030:host port is at 3030

-v /ssd/data/fuseki:/fuseki 	for faster access to fuseki ssd is allocated
 
-e ADMIN_PASSWORD=pw123 	default password is set to “pw123”

-e JVM_ARGS=-Xmx2g 		JVM_ARGS will assign 1200 MiB for the heap
````

#### Use in Browser: 

URL to be used for accessing JENA : http://localhost:3030/index.html.

![](https://lh6.googleusercontent.com/YlQQxREUz7CuX2ZMx6SsO8XZHrM9C0z_SBzwWDRcQj6tZ36KfB0xW0zIO5oLuo4IweOgyTMHPHAGnFyWYF21PcORrvDXX0DYTZt15lbo1zZsuYrqWUNdlK4U2L21B2TqWkGPs59B)

To stop the container:
`docker stop fuseki`

To remove the container:
`docker rm fuseki`

Research Document for JENA-Fuseki:
[~~creation and integration for apache jena fuseki~~](https://docs.google.com/document/d/1y1eKsilYeaYx2vqt49aBcpe-suaiRsX7CfZGFGEjZVg/edit?usp=sharing)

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