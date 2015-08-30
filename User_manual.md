## Introduction
Semantic_forms is both a generic semantic web navigation and annotation application,
and a framework to build business applications centered on forms (input and display only).
All data and data model leverage on W3C's semantic web recommandations. 

Regarding the implementation, Semantic_forms leverages on Jena TDB, Play! Framework and Scala.

Semantic_forms is fonctional out the box, once you've built it from sources.
You can navigate in your RDF (Turtle, Json-LD) data loaded in Jena TDB as easily as navigating FOAF profiles on internet, or mixing both.

https://github.com/jmvanel/semantic_forms/tree/master/scala/forms_play


## Navigating
Pasting a downloadable URI, say \<U1\>, be it a dbpedia , or FOAF profile, or an ontology, loads it into the Jena TDB database, and as a side effect, displays the triples

```turtle
<U1> ?P ?O .
```
as dbPedia itself does.

The Jena TDB database acts as a cache for Internet RDF data, which means:

- displaying the second time is much quicker;
- taking into account HTTP headers, the data can be reloaded if the remote source is changed
- downloaded data is used for all application's purposes: displaying triples, forms, labels (from rdfs:label and other predicates), searching, ...

## Loading semantic data
The next main thing to understand for using the app is that ???

## Editing

And once you've uploaded an ontology, you can paste a class URI in the "create instance" field , and the inferred form for the class will be displayed.

???

