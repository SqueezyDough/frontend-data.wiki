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
Here I select all nodes and give it the newly updated nodes variable.
```
d3.select(".network").select(".nodes").selectAll(".node")
  .data(nodes)
```


## Resetting the nodes