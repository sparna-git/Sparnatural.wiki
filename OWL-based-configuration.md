# Sparnatural OWL-based configuration

Sparnatural can be configured using an OWL file edited in [Protégé](http://protege.stanford.edu) and saved in Turtle.

Sparnatural can also be configured with an [JSON-based configuration], but OWL-based configuration brings:
- an editing environement (Protégé);
- formal machine-readable links from Sparnatural configuration to business ontology;
- sharing, publishing and reusing configurations;
- hosting configuration in different (CORS-enabled) servers than where Sparnatural is deployed;

This documentation assumes you are familiar with Protégé.

# Sparnatural configuration ontologies

Sparnatural comes with 2 ontologies that need to be imported (through `owl:imports`) in your own configuration ontology:
1. A core configuration ontology at http://data.sparna.fr/ontologies/sparnatural-config-core
2. A datasource configuration ontology at http://data.sparna.fr/ontologies/sparnatural-config-datasources

# How to define and publish your own configuration ?

1. Create a new ontology in Protégé;
2. Import the 2 Sparnatural configuration ontologies from your ontology;
3. Specify your configuration;
4. Save your ontology **in Turtle** (this is mandatory);
5. Publish your configuration at a [CORS-enabled](https://enable-cors.org/) location; the easiest way to do this is to host it in a Github repository or Gist;
6. Provide the URL to your configuration ontology in Sparnatural configuration. For a file hosted on Github, this must be the "raw" link to the file, that is the link returning the turtle file, e.g. https://raw.githubusercontent.com/sparna-git/Sparnatural/master/demos/sparnatural-demo-semapps/sparnatural-config-semapps-meetup.ttl

