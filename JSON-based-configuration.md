
## Sparnatural JSON configuration

Sparnatural can be configured using a JSON(-LD) data structure. The data structure looks very much like [JSON-LD](https://www.w3.org/TR/json-ld/), but is really interpreted and parsed like a JSON, so stick with the JSON keys given below.

Sparnatural can also be configured with an [[OWL-based configuration]] editable in [Protégé](https://protege.stanford.edu/). JSON configuration will look more familiar for programmers.

## Structure of the JSON configuration

The JSON configuration consists of :
1. A fixed `@context` declaration
1. A URI for the configuration
1. A list of classes declaration
1. A list of properties declaration

## Minimal JSON configuration

A minimal JSON configuration for Sparnatural looks like the following example. It declares 1 class `foaf:Person` and a single property `foaf:knows` that has `foaf:Person` as its domain and range (a Person can know another Person). The config is stored in a `config` javascript variable that will be passed as a parameter to init Sparnatural.

```javascript
    <script>
var config = 
{
  "@context":
  {
    "Ontology" : "http://www.w3.org/2002/07/owl#Ontology",
    "Class" : "http://www.w3.org/2002/07/owl#Class",
    "ObjectProperty" : "http://www.w3.org/2002/07/owl#ObjectProperty",
    "label": "http://www.w3.org/2000/01/rdf-schema#label",
    "domain": {
      "@id": "http://www.w3.org/2000/01/rdf-schema#domain",
      "@type": "@id"
    },
    "range": {
      "@id": "http://www.w3.org/2000/01/rdf-schema#range",
      "@type": "@id"
    },
    "unionOf": {
      "@id": "http://www.w3.org/2002/07/owl#unionOf",
      "@type": "@id"
    },
    "subPropertyOf": {
      "@id": "http://www.w3.org/2000/01/rdf-schema#subPropertyOf",
      "@type": "@id"
    },
    "faIcon": "http://data.sparna.fr/ontologies/sparnatural-config-core#faIcon",
    "sparqlString": "http://data.sparna.fr/ontologies/sparnatural-config-core#sparqlString",
    "sparnatural": "http://data.sparna.fr/ontologies/sparnatural-config-core#",
    "datasources": "http://data.sparna.fr/ontologies/sparnatural-config-datasources#",
  },
  "@graph": [
    {
      "@id" : "http://labs.sparna.fr/sparnatural-demo/onto",
      "@type" : "Ontology"
    },
    {
      "@id" : "http://xmlns.com/foaf/0.1/Person",
      "@type" : "Class",
      "label": [
        {"@value" : "Person","@language" : "en"},
        {"@value" : "Personne","@language" : "fr"}
      ],
      "faIcon":  "fas fa-user"
    },
    {
      "@id" : "http://xmlns.com/foaf/0.1/knows",
      "@type" : "ObjectProperty",
      "subPropertyOf" : "sparnatural:ListProperty",
      "label": [
        {"@value" : "knows","@language" : "en"},
        {"@value" : "connait","@language" : "fr"}
      ],
      "domain": "http://xmlns.com/foaf/0.1/Person",
      "range": "http://xmlns.com/foaf/0.1/Person"
    }
  ]
}
;
    </script>
```

## JSON @context

Copy-paste the `@context` key given in the minimal example and do not modify it. Keep it like this for your own configuration.

## Configuration URI

This part specifies a URI for your configuration, this is not used for reading/parsing the configuration, and is here only for compatibility with an OWL-base configuration. Just specify any URI here, and don't bother too much. You can use whatever URL Sparnatural will be inserted in, and append `/config` at the end :

```json
   {
      "@id" : "http://mysite.com/coll-page-with-sparnatural/onto",
      "@type" : "Ontology"
    }
```


## Classes configuration

The configuration lists the types of entities that are searchable in Sparnatural. These types either map to real RDF resources, or are used to express search criterias on literal values.

Each class is described with:
1. a URI
1. a label (or multiple multilingual labels)
1. an icon (optional but recommended)
1. a mapping to a SPARQL string (optional)

### URI

This is the URI of the class/type. It is either the URI of a class in the data graph to be queried, or a custom URI that is mapped to one or more other classes in the underlying data graph (using `sparqlString` key, see below).

Typical class declaration corresponding to a known type URI:

```
    {
      "@id" : "http://xmlns.com/foaf/0.1/Person",
      "@type" : "Class",
      ...
    },
```

Typical class declaration mapped to other classes in the data:

```
    {
      "@id" : "http://mysite.com/coll-page-with-sparnatural/onto#ArtworkType",
      "@type" : "Class",
      "sparqlString" : "<http://www.w3.org/2004/02/skos/core#Concept>; skos:inScheme <http://mysite.com/vocabulary/TypesOfArtwork>"
      ...
    },
```

(see below).

### Labels

### Icon or Font Awesome icon

### SPARQL String or equivalent class



## Properties

### URI

### Labels

### Domain and Range

### Widget

### SPARQL String or equivalent property or property path

### Literal properties