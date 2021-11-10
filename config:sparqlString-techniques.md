## How to set a "negative" mapping for a class ? (all Records that do _not_ have a type = X)

- The raw SPARQL query that is generated :

```
SELECT ?this
WHERE {
	?this rdf:type maconfig:Repertoire .
}
```

- a typical "positive" mapping of the form `<http://exemple.org/ontology#Record> ; <http://exemple.org/ontology#hasType> <http://exemple.org/ontology#X>` will yield

```
SELECT ?this
WHERE {
	?this rdf:type <http://exemple.org/ontology#Record> ; <http://exemple.org/ontology#hasType> <http://exemple.org/ontology#X> .
}
```

- To set a negative criteria, the simplest solution is to use a variable with a `FILTER( != X)` :

```
  <http://exemple.org/ontology#Record> ; <http://exemple.org/ontology#hasType> ?recordType . FILTER(?recordType != <http://exemple.org/ontology#X>)
```

Generated SPARQL :

```
SELECT ?this
WHERE {
	?this rdf:type <http://exemple.org/ontology#Record> ; <http://exemple.org/ontology#hasType> ?recordType . FILTER(?recordType != <http://exemple.org/ontology#X>)
}
```

Make sure the properties that use a list widget are using a datasource that includes the range criteria (see below).


## How to map a Sparnatural class to more than one class ?

- use a SPARQL String with this pattern :

```
?docType VALUES ?docType { <http://exemple.org/ontology#X> <http://exemple.org/ontology#Y> }
```

Generated SPARQL

```
SELECT ?this
WHERE {
	?this rdf:type ?docType . VALUES ?docType { <http://exemple.org/ontology#X> <http://exemple.org/ontology#Y> }
}
```

Another solution can be to declare multiple owl:equivalentClass on the Sparnatural class, pointing to all classes in the business ontology that are equivalent to this one.

## How to create a "Boolean criteria"

> I want my users to search for all Records that have an electronic reproduction (just testing the presence of the reproduction, not selecting a precise reproduction)

1. Set a sparqlString on the class, either by mapping it to a simple class in your business ontology, or a more complicated pattern
1. use a NonSelectableProperty in the configuration. The NonSelectableProperty will allow the user to test the presence of the property (combined with the type coming from the class), but will not allow to search for a value. Using the "WHERE" is still possible.

## How to specify a list datasource that takes into account the type of the values ?

The default datasources for lists provided in Sparnatural configuration do use the type of the range value, they simply lists all the values found for the property or property path.
In case the sparqlString you have defined for a class you use as the range of a list property is _more restrictive_ than the set of possible object for the value of the properties, you must create another datasource that takes into account this filtering.
To do that:
1. Go in "Individuals by Class" in Protégé
1. Create a new individual of the class "Datasource > SparqlDatasource"
1. Name it e.g. `list_rdfslabel_with_range_alpha`
1. Set the property `queryTemplate` on this individual, and select as the value either the query template `query_list_label_with_range_alpha` or `query_list_label_with_range_count` (depending if you want to have a list ordered alphabetically or by descending number of occurrences)
1. Set the annotation `labelProperty` on that same individual to the URI of the property you want to use to fill the list
1. Use that newly created datasource as the datasource of your property

## How to specify a criteria to search on a Literal ?

1. Use a property under "SearchProperty"
1. Do not give it a datasource as it is a plain text field
1. The range of such a property must be a class that is under `rdfs:Literal`
1. The resulting criteria is a `FILTER(REGEX(....))` in the generated SPARQL