CKAN>  https://ckan.org/

# CKAN CRAWLER 
It scrapes CKAN metastores and can specifically filter RDF datasets.
Implemented scrapers are (can be extended, read further):
* [data.gov](http://catalog.data.gov)
* [datahub.io](http://datahub.io)
* [opencanada](http://open.canada.ca/data/en/)
* [publicdata.eu](http://publicdata.eu/)

GitHub repo at https://github.com/dice-group/ckan-aggregator-py is a python project used as an inspiration and is extended to java for a tailored use.

**NOTE:** CkanCLient is an outdated library which is replaced by CkanAPI.

[CKANAPI](https://github.com/ckan/ckanapi)'s CLI provides a better functionality over CKANCLIENT. 

### Approach:
Use of JYTHON 2.7.1 to integrate CKANCrawler to SQUIRRELCrawler
* JYTHON 2.7.1 INCOMPATIBLE WITH UBUNTU 18.04
* JYTHON implementation will not work with newer versions of JAVA 8+
> Follow https://bugs.launchpad.net/ubuntu/+source/jython/+bug/1771476
* CkanAPI  needs a correct protocol for URL (http*s*://www.example.com)
> more information checkout https://github.com/ckan/ckanapi/issues/95

## Alternate Approach
CKANCrawler as a PYTHON micro-service and communication with SQUIRREL using [RabbitMQ](https://www.rabbitmq.com/)
https://codeburst.io/using-rabbitmq-for-microservices-communication-on-docker-a43840401819

# LINK TO PYTHON REPOSITORY FOR [CKANCrawler](https://github.com/varunmaitreya/CKANCrawler)
https://github.com/varunmaitreya/CKANCrawler

## Features of CKANCrawler
* Communication with SQUIRREL Crawler
* SQUIRREL identifies CKAN URLs and invokes CKANCrawler
* [CKANAPI](https://github.com/ckan/ckanapi) is used to dump all metadata of CKAN URL into [JSONL](http://jsonlines.org/) dumps
* [CKANEXT-DCAT](https://github.com/ckan/ckanext-dcat) is used to harvest, extract JSONL dumps into Triples
* After RDF SERIALIZATION, Triples are divided into individual chunks of < 1GB and communicated back to SQUIRREL
* URIs will be identified by Worker and list of new URIs for crawling is stored by Frontier

**NOTE:** [CKAN](https://github.com/ckan/ckan) and [CKANEXT-HARVEST](https://github.com/ckan/ckanext-harvest) are prerequisites for CKANext-DCAT.

A Docker image is provided [here](#) for installing CKANCrawler and using it.
Base image used: ubuntu:bionic



creation of docker image based on ubuntu for installing virtualenv python3
https://stackoverflow.com/a/49716605/5381788
