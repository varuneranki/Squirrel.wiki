CKAN>  https://ckan.org/

# CKAN CRAWLER 
It scrapes CKAN metastores and can specifically filter RDF datasets.
Implemented scrapers are (can be extended, read further):
* [data.gov](http://catalog.data.gov)
* [datahub.io](http://datahub.io)
* [opencanada](http://open.canada.ca/data/en/)
* [publicdata.eu](http://publicdata.eu/)

GitHub repo at https://github.com/dice-group/ckan-aggregator-py is a python project used as a base and is extended to java for a tailored use.  

### ISSUES FACED INTEGRATING PYTHON PROJECT INTO JAVA
* JYTHON 2.7.1 INCOMPATIBLE WITH UBUNTU 18.04 

Follow https://bugs.launchpad.net/ubuntu/+source/jython/+bug/1771476
> USE JYTHON 2.7.0 TEMPORARYLY UNTIL BUGS ARE FIXED.
* DO NOT SETUP VIRTUALENV AND PYTHON ACCORDING TO https://github.com/dice-group/ckan-aggregator-py 
> Jython will be enough to handle everything
* CkanCLient is an outdated library which is replaced by CkanAPI
> This will have some more issues
* CkanAPI  needs a correct protocol for URL (http*s*://www.example.com)
> more information checkout https://github.com/ckan/ckanapi/issues/95

> also needs to run with sudo for the first time if it's a seperate user




communication with rabbitmq
https://codeburst.io/using-rabbitmq-for-microservices-communication-on-docker-a43840401819

creation of docker image based on ubuntu for installing virtualenv python3
https://stackoverflow.com/a/49716605/5381788

virtualenvwrapper vs virtualenv
https://saurabh-kumar.com/blog/virtualenv-vs-virtualenvwrapper.html

postgresql installation failures https://askubuntu.com/a/856122

