
# Customize generic application

The operations to create a business application with the semantic_forms web framework are described below in the logical order.

We remind that the generic application is perfectly usable out of the box, see [[User_manual]]. However, it is better to preload common RDF vocabularies and related form specifications and I18N translations, see: [preloading-rdf-content](https://github.com/jmvanel/semantic_forms/tree/master/scala/forms_play#preloading-rdf-content) .

The more basic README information (run locally from sources or from distribution, setting a IDE project, RDF and Lucene database administration) is here:
`https://github.com/jmvanel/semantic_forms/tree/master/scala/forms_play#play-framework-implementations`

## The ingredients of the forms receipe
The forms receipe is cooked fresh at each HTTP request!

Case of existing instance:
```
instance URI		|	
form specification(?)	|----> form	
ontology		|	
overriden labels	|
```

Case of creating new instance:
```
class URI, or		|	
form specification	|----> form	
ontology		|	
overriden labels	|
```

## Create specific ontology
The ontologies are to be stored in the database.
They specify basically:
- properties having rdfs:domain and rdfs:range.
- classes which are the domain and/or range of properties

For instance, the property foaf:currentProject goes from class foaf:Person to class foaf:Project .

Just like any data, the ontologies are managed by the 
[semantic cache](https://github.com/jmvanel/semantic_forms/wiki/User_manual#the-rdf-cache-and-database).

They can be loaded either by the top page field in the generic application
( see [navigating](https://github.com/jmvanel/semantic_forms/wiki/User_manual#navigating) and
[loading semantic data](https://github.com/jmvanel/semantic_forms/wiki/User_manual#loading-semantic-data)
), 
or offline by the `tdb.tdbloader` Jena utility (see [database administration](https://github.com/jmvanel/semantic_forms/blob/master/scala/forms_play/README.md#database-administration)).

An ontology (RDF vocabulary) can be created with any tool:

- with Protégé ontology editor
- in Turtle with a text editor and syntax coloring (Vim, gedit, ...)

We don't have yet the ability within semantic_forms to create or edit an RDF vocabulary; this related to issue #24 
https://github.com/jmvanel/semantic_forms/issues/24

## Create specific form specification
By default, an automatic form generated in semantic\_forms contains all the available RDF properties for given OWL class, for a creation form. For an pre-filled form (modification form), the form contains all the available RDF triples in the triple database.

A form specification allows to:
- specify which RDF properties, and in in which order, will be displayed for which OWL class
- specify details of how a property will be displayed for edition ( mainly, use DBPedia lookup )

Here is an example of a form specification that is loaded by program

    deductions.runtime.sparql_cache.PopulateRDFCache
It says "for foaf:Person, for an empty form (creation form), use only there properties in this order" : 
```turtle
<personForm>
  form:classDomain foaf:Person ;
  form:showProperties (
	foaf:givenName foaf:familyName
	foaf:homepage
	foaf:mbox
	foaf:phone
	foaf:img
	foaf:topic_interest
	foaf:knows
	foaf:currentProject
	cco:expertise
  ) .
```
See https://github.com/jmvanel/semantic_forms/blob/master/scala/forms/form_specs/foaf.form.ttl for the complete file.

As you can see, a form specification basically is an ordered list of RDF properties.
A form specification has an URI that is used in the /form web service.
It is stored in the SPARQL database.

We don't have yet the ability within semantic_forms to create or edit a form specification; this is related to issues : 
https://github.com/jmvanel/semantic_forms/issues/28
https://github.com/jmvanel/semantic_forms/issues/22

However, there is a useful utility that writes a skeleton of a form specification from a given OWL class:
[FormSpecificationsFromVocabApp](https://github.com/jmvanel/semantic_forms/blob/master/scala/forms/src/main/scala/deductions/runtime/abstract_syntax/FormSpecificationsFromVocab.scala)

## Add specific pages
### Client side with SF Web services API
It is possible to create applications from the zip release, without recompiling the Play! application.
Two services are used for this: `/form` and `/files`.

The `/form` web service is the most flexible way to generate forms within the layout of your application pages.
Here is an example of a web page using JavaScript to call the 3 different variants of the /form web service:
http://ldp.virtual-assembly.org:9111/assets/example1.html
There a 3 variants:

- Display existing data about a subject URI
- Create a new instance of a given OWL class
- Modify (edit) existing data

The HTML + JS source code is here:
https://github.com/jmvanel/semantic_forms/blob/master/scala/forms_play/public/example1.html

Here is a fragment of JavaScript in this page:
```JavaScript
// Edition: give URI instance (FOAF profile), and form specification URI
		loadForm(
			'/form?displayuri=' + encodeURIComponent( 'http://jmvanel.free.fr/jmv.rdf#me' ) +
			'&formuri=' + encodeURIComponent( 'http://deductions-software.com/ontologies/forms#personForm' ) +
			'&Edit=yes',
			'edit' );
```

The service `/files` allows to deploy static files in local `files/` directory and sub-diretories. This is where you will deploy your specific application files like example1.html above. The files are served like Apache does: dynamically added files, even during runtime, are served.    

###   Using (X)HTML templates

Using plain Scala XHTML templates, or Play! style templates, it is possible to call the method corresponding to  the /form web service: ApplicationFacade's method htmlFormElemJustFields() .

https://github.com/jmvanel/semantic_forms/blob/master/scala/forms/src/main/scala/deductions/runtime/services/ApplicationFacade.scala#L32

# Customizing the form generator
Look at the code in the package deductions.runtime.html .

