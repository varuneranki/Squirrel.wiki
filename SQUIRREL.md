# SQUIRREL

![SQUIRREL updated (20.11.2017)](https://philippheinisch.de/img/PG/squirrel_components_updated.pdf) is our link-data-crawler. We should develop him.

***

## Overview (from 20.10.2017)

![Overview about SQUIRREL from 20.10.2017](https://www.philippheinisch.de/img/PG/Components_SQUIRREL.pdf)

### data.uri

The "links" of the Linked-data. All belong to CrawableUri's and they have a specific byte pattern (maybe contains IP adresses). There are 3 types:

#### DEREFERENCEABLE

You have a URI, take a URI and send a request

=> E.g.: http://w.de/Berlin -> DEREFERENCEABLE: means you can open them, to get to know information about Berlin **(answer is expected as RDF)**

#### SPARQL

URI endpoint - here you can ask the endpoint with SPARQL questions to "download" the conent.

#### DUMP

URI is a dump file

### Fetcher

Strong component between Workers and sink.

Fetches triples from a dump, FTP or with SPARQL in put it into the sink

### Frontier

A Frontier is a central class of the crawler managing a queue of URIs that should be crawled in the future => Worker. This includes to give access to the queue in terms of

1. getting the next URIs to crawl
1. adding new URIs to the queue

Note that the Frontier has the ability to check whether a URI should be crawled and, thus, should be added to the queue or not. For example, a Frontier might not add a URI that has already been crawled.

#### RDBConnector => rethinkDB

Stores the (pending) URIs
~~Queue: ``RDBQueue extends AbstractIpAddressBasedQueue``~~

Contains to tables:
- Table 1: Pending-URIs-Queue: Dictionary<ipAdress, hashMap<URI>> 
- Table 2: List of URIs already known/ used= crawled by Frontier [Set<URIs>]

_Note: if we want, we can use something other for the URI-storing-task!_

#### Queue

##### URIQueue

managing the URIs that should be crawled next.

~~Until yet it seems there is no implementation for that. Michael?~~

###### IpAddressBasedQueue

This extension of the {@link UriQueue} interface defines additional methods enabling the queue to manage the retrieving of chunks of URIs based on IP addresses. If a chunk is returned by this queue, the IP addresses are marked as blocked. No other chunk will contain URIs of these IP addresses until the method {@link #markIpAddressAsAccessible(InetAddress)} is called to free the IP address.

### Rabbit

![RabbitMQ logo](http://www.rabbitmq.com/img/RabbitMQ-logo.svg)

Rabbit is a communication [container](../Docker), that reminds on the internet. With the rabbitMQ, you can send and receive **Java objects** or JSON objects. The principle behind is the producer-consumer-principle in combination with queues. There can be different queues, each queue is like an own separate sub-container.

- Producer: class-object/ container, that's produce data. It adds the data a certain queue as byte streams.
- Consumer: class-object/ container, that's consumes data. It observes a certain queue and whenever there is something in it, it gets and removed it from the front of the queue to the end, byte stream by byte stream

To get an idea how to use the rabiitMQ, read this [toturial](http://www.rabbitmq.com/tutorials/tutorial-one-java.html). Notice, that there is already a rabbitMQ-container:

````java
//Build rabbit queue to the web (producer)
ConnectionFactory factory = new ConnectionFactory();
factory.setHost("rabbit");
factory.setUsername("guest");
factory.setPassword("guest");
Connection connection = factory.newConnection();
webqueuechannel = connection.createChannel();
webqueuechannel.queueDeclare(WEB_QUEUE_NAME, false, false, false, null);
````

If you want to have a closer look at the queues while there is a `docker compose` running, just visit this [link](http://localhost:15672/). Password and Username is `guest`.

#### Rabbit in SQUIRREL

The rabbit is used for following communications:

- Frontier --> Web-Service
- Frontier --> Worker

Further classes:

- ~~``RabbitMQHelper``: A simple helper class that manages the translation from Java objects into JSON byte arrays and back.~~ _Now [serialized](http://openbook.rheinwerk-verlag.de/javainsel9/javainsel_17_010.htm#mj4cfaf8e1986ce009185bb267467eb491) Java objects are sent instead of JSON, but it's still a byte array_

##### msgs

Contains UriSet, UriSetRequest and CrawlingResult

### Robots

Has nothing to to do with Bots (Crawlers), but with the [robots.txt](en.wikipedia.org/wiki/Robots_exclusion_standard) file on a Server, that should be read from the Crawler => Worker.

### Sink

work with the Triple store!

- stores the resources in a Map with an underlying Model
- has a ``closedSinks`` list: Set of URIs for which the sink has already been closed.

### Worker

2 main methods:

- ``crawl(List<CrawleableUri> URIs)``: Crawls the given URIs and sends URIs that have been found while crawling to the frontier.
- ``performCrawling(CrawleableUri uri, List<CrawleableUri> newUris)``: Crawls the given URI and adds new URIs that have been found while crawling to the given list of new URIs.

***

## More detailed look to the components and their relationships

### Frontier

The frontier now keeps track of all currently working workers and recognizes if some worker is dead.
What might be strange in the code: There is an interface called 'Frontier' which is implemented by both the classes 'FrontierImpl' and 'WorkerComponent'. So, the WorkerComponent is also a frontier for the worker.

![](https://philippheinisch.de/img/PG/uml_WorkerFrontier.png)

#### Worker

_restructuring..._

- each Worker is _process_, that runs on a different (virtual) machines **_(see Docker-Container)_** as the Crawler itself
  - contains e.g. 2 Threads, one Crawlerthread and one Observer-"I'm alive"-Thread
- the Frontier has not (and should not) have a List of all Workers, but each Worker has a reference to the Frontier
  - we have not to handle connection errors (not implement ISO-OSI new)
- the Frontier provides URI packets. Each packet has a set of URIs - all have the same IP-address as reference (consider the _robots.txt_). The Frontier assign each free Worker exact one packets - if the Work is done, the Worker is free again
  - TODO: Workers may take a long time to finish one packet - don't work with Timeouts, but with: "I'm alive!"
  - direct note from the conversation: _"what we are doing is our front end has a queue has packages of URI, each URI has an IP. IP is blocked until its completely handled by the worker._
  _what happens if worker dies suddenly? that means frontier needs to handle that worker has died and has to reassign the IP knowing worker is dead."_

### Sink

_pending..._
- [General linked data](www.w3.org/standards/semanticweb/data.html)

#### Triple-store sink

The key is RDF!


***
Triple store = RDF store = linked data store

- TODO: define the Metadata, e.g. upb.com/gr has been crawled on 16.10.2017 17:06.
  - [Cublin Core Metadata Initiative Terms (or just DCTerms)](www.dublincore.org/documents/dcmi-terms/) gives a lot of general properties that could be used to store meta data about crawled resources. I am not sure whether one of them is useful but you might want to have a look.
  - [XSD](www.w3.org/2001/XMLSchema#) is used for expressing literals, e.g., date/time values, e.g: `"42"^^xsd:integer`
***

**USE** Triple-Store, not implement it new… and the choice of the Triple-Store-DB is: [Virtuoso](http://docs.openlinksw.com/virtuoso/rdfandsparql.html)