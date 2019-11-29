## Updating the data
Whenever the user clicks on a node, you will only see other nodes that are directly references by that node. This provides a cleaner view of the requested data where you only see what you need. From here the user can either click on another node which will show nodes that are referenced by that one or reset the entire graph so you will see everything again.

## Update parameters
My update function takes 3 parameters where the last one is used to pass the id from which the data is filtered. 
```
 function update(nodes, links, sourceNode) { ... }
```

## Filtering the data
### Searching for links
Here I use the id from the source node to look for all the references which are stored inside the simulation. It iterates over the links from the simulation and returns everything where the id from the source node is referenced in the target or source property.
```
// save all nodes inside the simulation
const allNodes = simulation.nodes();
const allLinks = simulation.force("link").links();

if (sourceNode) {
 const centerNode = allNodes.filter(d => d.id === sourceNode.id)
   links = allLinks.filter(d =>
      centerNode.includes(d.source) ||
      centerNode.includes(d.target))
... }
```

### Searching for nodes 
Next I search for the nodes that are referred by the links. I basically do the same trick as I look if any of the link's target or source property matches with the id from any of the nodes of the simulation.
```
nodes = links.map(d => {
    return allNodes.filter (item =>
           d.source.id.includes(item.id) ||
           d.target.id.includes(item.id))
    }).flat()
```

## Update the data
![Site](https://github.com/SqueezyDough/frontend-data/blob/master/github/site.png)
### Select the nodes
Here I select all nodes and give it the newly updated nodes variable.
```
d3.select(".network").select(".nodes").selectAll(".node")
  .data(nodes)
```

### Join
I've used the new join function that comes with d3 v5 to update the data.
> D3’s data join lets you specify exactly what happens to the DOM as data changes. This makes it fast—you can minimize DOM operations—and expressive—you can animate enter, update and exit separately. Yet power comes at a cost: the data join’s generality makes it hard to learn and easy to forget.

Source: [Observable](https://observablehq.com/@d3/selection-join)

Here I use join and enter which will create an enter for my new data.
```
.join( enter => {
     const nodeEnter = enter.append("g").attr("class","node")

    // node events
    ...
```

#### Add events
Next I add events so every new element has the right click events. These events are to handle the tooltip and I append the infobox for additional information about then node.
```
 // node events
.on('click', d => {
    update(nodes, links, d)
    nodeInfo.html(`<span class="node-info__label">${d.label}</span> <a class="node-info__link" href=${d.id} target=__blank>${d.id}</a>`)
            .style("display", "block")
})
.on("mouseover", d => {
    return tooltip.style("visibility", "visible")
                    .text(d.label)
})
.on("mousemove", () => {
    // tt positioning: https://www.d3-graph-gallery.com/graph/interactivity_tooltip.html
    return tooltip.style("top", (event.pageY-10)+"px").style("left",(event.pageX+10)+"px")
})
.on("mouseout", () => {
    return tooltip.style("visibility", "hidden")
}).attr("transform", function(d) {
    return "translate(" + d.x + "," + d.y + ")";
});
```
The last line is to reposition the nodes.

#### Append circles
The last step is to append the circle in my enter selection. Here I do an additional check to determine the size of the circle based on its type. I also add the **drag helpers** so the circles can be dragged individually.
```
// node circles
nodeEnter.append("circle")
.attr("r", function(d) {
    if (d.type === "node") {
        return 10;
    } else {
        return 6;
    }
})
.attr("class", d => `type-${d.type}`)
.call(d3.drag()
    .on("start", dragstarted)
    .on("drag", dragged)
    .on("end", dragended));
```

### Update 
![Update](https://github.com/SqueezyDough/frontend-data/blob/master/github/update.png)
The update pattern simply works with using `update =>` and then add the pattern for updating. Here I only update the data I need to update which are the node size and the type. 
```
update.select("circle").attr("r", function(d) {
        if (d.type === "node") {
            return 10;
        } else {
            return 6;
        }
}).attr("class", d => `type-${d.type}`)
```

## Resetting the nodes
To reset the nodes I use Ann event listener on the reset button. This button calls the update function again and passes all nodes and links as arguments.
```
d3.select(".reset-nodes")
     .on('click', () => {
            update(allNodes, allLinks)
            nodeInfo.html(``)
                 .style("display", "none")
     })
```