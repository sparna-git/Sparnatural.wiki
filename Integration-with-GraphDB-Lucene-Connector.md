## Introduction

GraphDB provides an integration with Lucene using the [GraphDB Lucene Connector](http://graphdb.ontotext.com/documentation/free/lucene-graphdb-connector.html). This connector allows to create powerful full-text indexes of text properties in the graph, and write queries that combine both full-text and graph criteria, such as _"Give me the list of museums that display an artwork whose title contains word 'peace'"_

Sparnatural can be integrated with such a GraphDB Lucene index both to feed autocomplete fields and also for SPARQL query generation as described below.

## Create the index

Refer to the [GraphDB Lucene Connector documentation](http://graphdb.ontotext.com/documentation/free/lucene-graphdb-connector.html) for complete details. Here is the idea:

1. Determine the URI of the class for which you want to build the index;
2. List each literal property or path to store in the index;
    - Typically labels, names, titles, definitions, abstract, etc. 
    - but also the literal of _related entities_ in the graph, such as the name of the place where an event took place, the name of the author of a work, the labels of subject concepts, etc.
    - Each of these properties or path will go in a separate field in the index;
3. Create a "catchAll" field named `text` that will concatenate every other field in a single one;

## Example: create an index on SKOS Concepts in French

1. In GraphDB Workbench go to "Setup > Connectors", and create a new Lucene Connector;
2. Set its name to `ConceptIndex`
3. In field languages enter `fr`
3. In the "Types" field enter the full URI to index all SKOS Concepts : http://www.w3.org/2004/02/skos/core#Concept
4. Fill in the "Fields" entry to index `skos:prefLabel`s :
    - Field name = prefLabel
    - Property chain = http://www.w3.org/2004/02/skos/core#prefLabel
    - Uncheck the "facet" checkbox

![](https://github.com/sparna-git/Sparnatural/raw/master/documentation/graphdb-lucene-01.png)

5. Add a new "Field" entry by clicking on the "+" on the right, this time for `skos:altLabel`s :
    - Field name = altLabel
    - Property chain = http://www.w3.org/2004/02/skos/core#altLabel
    - Uncheck the "facet" checkbox
6. Repeat for `skos:hiddenLabel` if needed
7. `skos:definition` if needed
8. `skos:scopeNote` if needed
9. `skos:example` if needed

Then we need to create a new field `text` that will aggregate the content of every other fields. To do that declare a new "virtual field" named `text/prefLabel` to indicate that the content or field `prefLabel` should be copied in field `text` (refer to the parts about [copy-fields](http://graphdb.ontotext.com/documentation/free/lucene-graphdb-connector.html#copy-fields) combined with [multiple property paths](http://graphdb.ontotext.com/documentation/free/lucene-graphdb-connector.html#multiple-property-chains-per-field) per fields for details):
1. Create new Field named `text/prefLabel`
2. In property path, enter `@prefLabel`; this must correspond to the name of one of the fields created earlier, so if you chose different names, adjust accordingly;
3. Uncheck "facet"
4. Repeat by adding a new Field again, named `text/altLabel` and property path `@altLabel`
5. Repeat with `text/hiddenLabel` and property path `@hiddenLabel`
6. Repeat with `text/definition` and property path `@definition`
7. Repeat with `text/scopeNote` and property path `@scopeNote`
8. Repeat with `text/example` and property path `@example`

Here is how this part looks like:

![](https://github.com/sparna-git/Sparnatural/raw/master/documentation/graphdb-lucene-02.png)


## Feeding an autocomplete field with SPARQL using GraphDB Lucene Connector

## Integration with SPARQL query generation