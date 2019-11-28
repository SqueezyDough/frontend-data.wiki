## Project structure

I've set up the application to have a really simple structure while still using some modularity.

* public
* * images
* * index.html
* * site.css
* src
* * app.js
* * data.js
* * utils.js
* .gitignore
* LICENSE 
* package.json
* README.md

***

## Data flow
### index.html
#### Modules
I import 3 modules at the start of my script. These contain the functions to fetch the data, transform it and then pass it to the `drawGraph` function from the app module to draw the graph with the correct data.
```
// index.html

import * as data from "../src/data.js";
import * as app from "../src/app.js";
import * as utils from "../src/utils.js";

data.getLinks().then( linksList => {
    let links = utils.createLinksList(linksList);

    data.getNodes().then( nodesList => {
        let tmNodes = utils.getTmNodes(linksList);
        let nodes = utils.createNodes(nodesList, tmNodes);

        app.drawGraph(nodes, links);
    });
});
```

***

## Fetching data
### Getting all unique nodes
It is important for my data pattern to get a list of unique Nodes. With this query I get all nodes that refer to the highest node which is "Functionele categorie". From here we can get all other category nodes in the database. This function can be called from `index.html` because I export it in this file.
```
// data.js

function getNodes () {
    const url ="https://api.data.netwerkdigitaalerfgoed.nl/datasets/ivo/NMVW/services/NMVW-34/sparql";

    const query = `
    PREFIX dc: <http://purl.org/dc/elements/1.1/>
    PREFIX dct: <http://purl.org/dc/terms/>
    PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
    PREFIX edm: <http://www.europeana.eu/schemas/edm/>
    PREFIX wgs84: <http://www.w3.org/2003/01/geo/wgs84_pos#>
    PREFIX gn: <http://www.geonames.org/ontology#>
    SELECT ?tm ?tmLabel WHERE {
      <https://hdl.handle.net/20.500.11840/termmaster2802> skos:narrower* ?tm .
      ?tm skos:prefLabel ?tmLabel .
    } ORDER BY ?tmLabel
    `

    return runQuery(url, query);
}
```

### Getting all links
I execute another query to get all the links. The link should have a source and a target reference. This query gives me all references from the highest node.
```
function getLinks () {
    const url ="https://api.data.netwerkdigitaalerfgoed.nl/datasets/ivo/NMVW/services/NMVW-34/sparql";

    const query = `
    PREFIX dc: <http://purl.org/dc/elements/1.1/>
    PREFIX dct: <http://purl.org/dc/terms/>
    PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
    PREFIX edm: <http://www.europeana.eu/schemas/edm/>
    PREFIX wgs84: <http://www.w3.org/2003/01/geo/wgs84_pos#>
    PREFIX gn: <http://www.geonames.org/ontology#>
    SELECT ?tm ?tmLabel ?pred ?obj WHERE {
    VALUES ?pred { skos:narrower }
    <https://hdl.handle.net/20.500.11840/termmaster2802> skos:narrower* ?tm .
    ?tm skos:prefLabel ?tmLabel .
    ?tm ?pred ?obj .
    } ORDER BY ?tm
    `

    return runQuery(url, query);
}
```

### Running the query
After I have defined the query I run this function every time. It simply executes the query passed to this function and returns the results.
```
// run the query
function runQuery(url, query) {
    return fetch(url+"?query="+ encodeURIComponent(query) +"&format=json")
    .then(res => res.json())
    .then(json => {
        return json.results.bindings;
    });
}
```

***

## Transform the data
### Creating an array of links
I first create an array of links. I simply iterate over the json data from the query and create a new link object from it with the right structure for D3.
```
function createLinksList (array) {
    if (array) {
        return array.map( item => {
            let link = {};

            link.source = item.tm.value;
            link.predicate = item.pred.value;
            link.target = item.obj.value;

            return link;
        });
    }
}
```

### Creating an array of nodes
I do the same for the nodes, however with one significant difference. I check if the array of source nodes includes this item. If so, I know that this node has been referred by other nodes and is therefore both a parent and a child (Excluding the highest node). If not the node only has a parent node and no other children. I present this by adding a leaf or node type to the node which corresponds with the node references.
```
function createNodes(nodesList, tmNodes) {
    let nodes = nodesList.map( item => {
        let node = {};

        node.id = item.tm.value;
        node.label = item.tmLabel.value;

        if (arrayIncludes(node.id, tmNodes)) {
            node.type = "node";
        } else {
            node.type = "leaf"
        }

        return node;
    });

    return nodes
}
```

After all that it is time to pass the nodes and links to the d3 function in the `app.js` file.
```
app.drawGraph(nodes, links);
```



