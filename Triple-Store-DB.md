What is a triple store?

A triplestore or RDF store is a purpose-built database for the storage and retrieval of triples[1] through semantic queries. A triple is a data entity composed of subject-predicate-object, like "Bob is 35" or "Bob knows Fred".

![](https://ontotext.com/wp-content/uploads/2016/06/triple.jpg)

Apache Jena - TDB :

TDB is a component of Jena for RDF storage and query. TDB can be used as a high performance RDF store on a single machine.

Apache Jena Fuseki:

Apache Jena Fuseki is a SPARQL server. It can run as an operating system service, as a Java web application (WAR file), and as a standalone server. It provides security (using Apache Shiro) and has a "user interface" for server monitoring and administration.

See the specific example of a triple-Store-DB: [JENA](./JEN A)

Volume Binding:

When you start fuseki container; The data set of triples being loaded needs to be persistent even after terminating the container. For that:

1.Enable the option called persistent when uploading the dataset in Apache Jena Fuseki.

2.In the IDE you can change the volume binding location to a particular location in host computer where the Dataset 
  file will be saved in the mentioned specified location and will be reloaded when the container is started.



