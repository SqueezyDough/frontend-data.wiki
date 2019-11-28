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

## Data flow
### index.html
#### Modules
I import 3 modules at the start of my script. These contain the functions to fetch the data, transform it and then pass it to the `drawGraph` function to draw the graph with the correct data.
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



