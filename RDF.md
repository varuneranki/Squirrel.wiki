# RDF

Resource Description Framework

***
A presentation about RDF (Section 3) is in our Google-Drive-Folder, Step 1 - Gathering information [because of data protection reasons there is no link here]
***

## Short information

### RDF

- RDF based on Triples
  - Subject: URI or blank node
  - Predicate: URI
  - Object: URI, blank node or literal
- results in [Triple-Store-DB!](./Triple-Store-DB)
- you can draw the information as a graph
  - ![RDF Graph example](https://upload.wikimedia.org/wikipedia/commons/5/58/Rdf_graph_for_Eric_Miller.png)
  - in that case, the URI "http://www.w3.org/People/EM/contact#me" appears 4 times in total - we have 4 Triples

#### Details - words

- URI: I mean in that case an IRI _(International Resource Identifier)_
- blank node: nothing - just for the connection
- literal: a string, number, true/false... whatever you can imagine that is static (a simple object)
  - e.g.:
    - "Alle"
    - "guten"^^xsd:string
    - "Dinge"@de
    - "sind"
    - "3"^^xsd:integer

### RDFS

RDF Schema

- for Subject and Objects, you can define classes
  - `ex:Car rdf:type rdfs:Class .`
  - `ex:Car rdfs:subClassOf ex:Automobile .`
- for Predicates you can define properties
  - `ex:drives rdf:type rdf:Property .`
  - `ex:hasAge rdfs:domain ex:Person .`
  - `ex:hasAge rdfs:range xsd:nonNegativeInteger.`

# Detailed information

Look to the internet, e.g. [w3](https://www.w3.org/2001/sw/wiki/RDF). Or attend " L.079.05709 Foundations of Knowledge Graphs (in English)"

If you want to define your own predicates, use https://w3id.org/