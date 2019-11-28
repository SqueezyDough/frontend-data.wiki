## Getting the NMVW data 
Knowing which data I need for a network diagram it is now time to explain how I got it from our own database with sparql. I've spent some time with Ivo to come up with a good query to achieve this. And although Ivo thought it was really easy at first, it became an exercise with some trial and error.

```
PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX edm: <http://www.europeana.eu/schemas/edm/>
PREFIX wgs84: <http://www.w3.org/2003/01/geo/wgs84_pos#>
PREFIX gn: <http://www.geonames.org/ontology#>
SELECT ?tm ?tmLabel ?pred ?obj WHERE {
  VALUES ?pred { skos:narrower skos:broader }
  <https://hdl.handle.net/20.500.11840/termmaster2802> skos:narrower* ?tm .
  ?tm skos:prefLabel ?tmLabel .
  ?tm ?pred ?obj .
}
```
This was the first query we tried and it got us some good results. It gave us the subject, predict and the object. However the problem was that the subjects were not unique. This is obviously because a node can have multiple references. When transforming and presenting the data in my own network diagram I've quickly determined this problem. At this point I could choose to filter the subjects so that they were unique. However with a query this is easier to achieve.
