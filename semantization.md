# Introduction
My approach to semantization is to go as fast as possible to an RDF syntax, and then to treat it with RDF tools.
For XML, I use Gloze which makes a generic translation of XML, then a rule base in N3 with Euler / Eye.

## Convert XML in RDF
### Step 1: XML to raw RDF (direct mapping)
Prerequisite : have installed Gloze source in ~/src/Gloze .

```shell
BASE_URI="$HOME/mystuff"
XML_INPUT=/usr/share/accountsservice/interfaces/com.ubuntu.AccountsService.Input.xml
source ~/src/Gloze/setClasspath.sh
java -cp $LIBS \
    -Dgloze.lang=N3 \
    -Dgloze.base=$BASE_URI \
    -Dgloze.verbose=true \
  com.hp.gloze.GlozeURL \
    $XML_INPUT \
  > `basename $XML_INPUT.ttl`
```

### Step 2: raw RDF to meaningful RDF
Meaningful RDF means here RDF obeying a well-known vocabulary, and when possible referencing well-known URI's like those of dbPedia (Linked Open Data).
Let's take the example of a KML input, the sample in the [Wikipedia KML page](https://en.wikipedia.org/wiki/Keyhole_Markup_Language).

```xml
<kml xmlns="http://www.opengis.net/kml/2.2">
<Document>
<Placemark>
  <name>New York City</name>
  <description>New York City</description>
  <Point>
    <coordinates>-74.006393,40.714172,0</coordinates>
  </Point>
</Placemark>
</Document>
</kml>
```

Here is what is obtained by Gloze :

```turtle
@base          <file:///home/jmv/mystuff> .
</home/jmv/mystuff>  <http://www.opengis.net/kml/2.2#kml>
                [ <http://www.opengis.net/kml/2.2#Document>
                          [ <http://www.opengis.net/kml/2.2#Placemark>
                                    [ <http://www.opengis.net/kml/2.2#Point>
                                              [ <http://www.opengis.net/kml/2.2#coordinates>
                                                        "-74.006393,40.714172,0" ] ;
                                      <http://www.opengis.net/kml/2.2#description>
                                              "New York City" ;
                                      <http://www.opengis.net/kml/2.2#name>
                                              "New York City"
                                    ] ] ] .
```

As you can see, every instance of an XML tag becomes an instance of an RDF predicate. In beetwin predicates are inserted blank nodes introduced by the `[]` notation.
We could have given to Gloze the XML Schema of KML, but I don't bother that .

Our target vocabulary will be [WGS84 Geo RDF](https://www.w3.org/2003/01/geo/wgs84_pos#) (W3C's Geo ontology).
We could have chosen the GeoNames ontology:
http://www.geonames.org/ontology/documentation.html

Here are some N3 rules. N3 is language similar to SPARQL. In fact N3 was the main inspiration for SPARQL.

A KML Placemark becomes a Geo SpatialThing : 
```sparql
PREFIX kml: <http://www.opengis.net/kml/2.2#>
PREFIX geo: <http://www.w3.org/2003/01/geo/wgs84_pos#>
{?CONTAINER kml:Placemark ?PLACE} => {?PLACE a geo:SpatialThing}
```
A KML Placemark has a KML Point; W3C's Geo ontology does allow a SpatialThing to have several points through location property.
```sparql
{?PLACE kml:Point ?POINT} => {?POINT a geo:SpatialThing . ?PLACE geo:location ?POINT.}
```

A kml:name becomes a rdfs:label.
````sparql
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
{?S  kml:name ?NAME } => { ?S rdfs:label ?NAME }
```

description

TO BE CONTINUED

## Convert RDF in XML

```shell
BASE_URI="$HOME/mystuff"
TURTLE_INPUT=http://jmvanel.free.fr/jmv.rdf
source ~/src/Gloze/setClasspath.sh
java -cp $LIBS \
    -Dgloze.lang=N3 \
    -Dgloze.base=$BASE_URI \
    -Dgloze.verbose=true \
    -Dgloze.order=seq \
  com.hp.gloze.GlozeURL \
    $TURTLE_INPUT \
  > $TURTLE_INPUT.xml
```

