## Configuration parameters reference

### Constructor

```javascript
$('#ui-search').Sparnatural({
  	pathSpecSearch: 'config/spec-search.json',
  	language: "en"
  	// other parameters... see below
}) ;
```


### Parameters reference


| Setting / Description | Default value if not set |
| ----- | --------- |
| **pathSpecSearch** | `config/spec-search.json` |
| Relative URL to the JSON configuration file specifying the classes and properties to be displayed. |
| **language** | `en` |
| Language code to use to display the labels of classes and properties from the configuration file. | 
| **pathLanguages** | `config/lang/` |
| Relative path to the directory where the static labels file can be found for translation. | 
| **addDistinct** | `false` |
| Whether the `DISTINCT` keyword should be inserted to the generated SPARQL query. | 
| **typePredicate** | `c` |
| The type predicate to use to generate the type criteria. Defaults to rdf:type, but could be changed to wdt:p31 for Wikidata integration. | 
| **maxDepth** | `3` |
| Maximum depth of the constructed query (number of inner 'Where' clauses). | 
| **maxOr** | `3` |
| Maximum number of different values that can be selected for a given property criteria. | 
| **backgroundBaseColor** | `250,136,3` |
| The base color to use as the background. This color should be given in the format 'R,G,B'. Transparency is applied to the base color to generate the color gradient. | 
| **autocomplete** |  |
| A Javascript object providing the necessary functions for the autocomplete widget. See the [autocomplete reference](#autocomplete-reference) | 
| **list** |  |
| A Javascript object providing the necessary functions for the list widget. | 
| **dates** |  |
| A Javascript object providing the necessary functions for the date widget. |
| **onQueryUpdated** |  |
| A Javascript `function(queryString, queryJson) { ... }` taking as a parameter the SPARQL query String and the SPARQL JSON data structure.| 


### autocomplete reference

The `autocomplete` object must provide the following functions :

```
{
	/**
	 * This must return the URL that will be called when the user starts
	 * typing a few letter in a search field.
	 * @param {string} domain - The domain of the criteria currently being edited, i.e. type of the triple subjects.
	 * @param {string} property - The predicate of the criteria currently being edited
	 * @param {string} range - The range of the criteria currently being edited, i.e. type of the triple objects. This is the class of the entities being searched for.
	 * @param {string} key - The letters that the user has typed in the search field.
	 **/
	url : function(domain, property, range, key) {
		
	},
	listLocation: function(domain, property, range, data) {
		return data;
	},
	elementLabel: function(element) {
		return element.label;
	},
	elementUri: function(element) {
		return element.uri;
	},
	enableMatch: function(domain, property, range) {
		return false;
	},
}
```

### list reference


### dates reference