# /tools page : create your SPARQL queries and views

# Save user data

To save data of user having URI `user:XXX` , go to `/tools` page, and paste this in SPARQL CONSTRUCT field:
```sparql
CONSTRUCT WHERE {
GRAPH <user:XXX> {
  ?S ?P ?P .`
}}
```