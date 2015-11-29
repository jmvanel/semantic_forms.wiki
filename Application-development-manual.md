
# Customize generic application

## Create specific ontology
## Create specific form specification
By default, a form generated in semantic\_forms contains all the available RDF properties for given OWL class, for an empty form (creation form). For an pre-filled form (modification form), the form contains all the available RDF triples in the triple batabase. 

A form specification allows to:
- specify which RDF properties will be displayed for which OWL class
- specify details of how a property will be displayed for edition ( currently, use DBPedia lookup )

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
````

See https://github.com/jmvanel/semantic_forms/blob/master/scala/forms/form_specs/foaf.form.ttl for the complete file.

## Add specific pages
###   Using Play HTML templates
###   Using plain Scala XHTML templates
###   client side with SF Web services API

# Customizing the form generator