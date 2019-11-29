## Other presentations
### Adding labels
![Lables](https://github.com/SqueezyDough/frontend-data/blob/master/github/lables.png)

I first had a function which added labels to all red nodes. This however was really messy and instead I've used a tooltip.
```
function createLabels(node) {
    node.append("text")
        .attr('font-family',"Inconsolata")
        .attr('fill',"rgba(255,255,255,0.6)")
        .attr('x', 10)
        .attr('y', 3)
        .text(function(d) {
            if (d.type === "node") {
                return d.label;
            }
        })

    node.append("id")
        .text(function(d) { return d.id; });

    return node;
}
```

### Broken network
![Nodes](https://github.com/SqueezyDough/frontend-data/blob/master/github/nodes.png)

## Search a node 
Function to look for a node. I used d3 for this later.
```
function searchNode (nodeId, array) {
    let index = array.findIndex(id => id == nodeId)
    return array[index];
}
```

## Find references
This function gets all the references from a node.
```
function findReferences (nodeId, linksList) {
     return linksList.filter( item => nodeId === item.tm.value)
}
```

Then I create new links from that node. It them also got the Childs from that node. However did not need this function anymore because I did everything within `app.js`
```
function createLinksFromNode(tmNodes, linksList) {
    let targetNode = searchNode("https://hdl.handle.net/20.500.11840/termmaster2710", tmNodes);
    let directReferences = findReferences(targetNode, linksList);

    let childReferences = directReferences.map( ref => {
        return findReferences(ref.obj.value, linksList)
    })

    childReferences = childReferences.flat();
    let allReferences = directReferences.concat(childReferences);

    return allReferences;
}
```

## First update function
I've first used an update function that used a lot of redundant code. I didn't use merge or the new update pattern here, but it was good enough. It also stopped and restarted the simulation which was not needed. 
```
function update(sourceNode) {
    simulation.stop();

    const originalNodes = allNodes;
    const originalLinks = allLinks;

    // update pattern: https://livebook.manning.com/book/d3js-in-action-second-edition/chapter-7/142
    const centerNode = originalNodes.filter(d => d.id === sourceNode.id)
    const nodeLinks = originalLinks.filter(d =>
        centerNode.includes(d.source) ||
        centerNode.includes(d.target))

    const targetNodes = nodeLinks.map(d => {
        return originalNodes.filter(item =>
            d.source.id.includes(item.id) ||
            d.target.id.includes(item.id))
    }).flat()


    console.log(targetNodes)

    d3.selectAll(".node")
        .data(targetNodes, d => d.id)
        .exit()
        .transition()
        .duration(500)
        .style("opacity", 0)
        .remove()

    d3.selectAll(".link")
        .data(nodeLinks)
        .exit()
        .transition()
        .duration(400)
        .style("opacity", 0)
        .remove()

        // createLabels(node);

    simulation
        .nodes(nodes)
        .on("tick", ticked);

    simulation.force("link")
              .links(nodeLinks)

    simulation.alpha(.2)
    simulation.restart()
}
```

## Seperate tick functions
To make the tick less redundant I've tried to separate them in different functions. This didn't work as intended so I reverted to code to as it is now.
```
    function tickNode(node) {
        node
            .attr("transform", function(d) {
                return "translate(" + d.x + "," + d.y + ")";
            })
    }

    function tickLink(link) {
        link
            .attr("x1", function(d) { return d.source.x; })
            .attr("y1", function(d) { return d.source.y; })
            .attr("x2", function(d) { return d.target.x; })
            .attr("y2", function(d) { return d.target.y; });
    }
```
