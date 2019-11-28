## What is a force simulation?
A force simulation are one of the most complex type of graphs and are quite different from other graph types. D3indepth.com says the following:

> D3’s force layout uses a physics based simulator for positioning visual elements. Forces can be set up between elements, for example:
>
> * all elements repel one another
> * elements are attracted to center(s) of gravity
> * linked elements (e.g. friendship) are a fixed distance apart (network visualisation)
> * elements may not overlap (collision detection)
> * The force layout allows us to position elements in a way that would be difficult to achieve using other means.

### The basics
The simulation contains looks like this:
```
// simulation
    const simulation = d3.forceSimulation()
        .force("link", d3.forceLink().id(d => d.id).distance(20).strength(0.5))
        .force("charge", d3.forceManyBody())
        .force("center", d3.forceCenter(width / 2, height / 2))
``` 

#### Center
Pulls all nodes to the center of the container

#### Charge
Nodes repel from each other which prevents overlap

#### Link
Specifies that id is the link variable

##### Distance
Sets a specific distance between nodes

##### Strength
Sets a gravity weight which cane between 0 and 1 where 1 applies the most gravity to the nodes.

Each time the simulation iterates over the array the `ticked` function will be called. D3indepth.com continues with explain how. what you can do with force.
> * forceCenter (for setting the center of gravity of the system)
> * forceManyBody (for making elements attract or repel one another)
> * forceLink (for creating a fixed distance between connected elements)


### ForceLink
The most important function for a network graph is ForceLink. It links the nodes together based on an array of objects which all have a `target` and a `source` property where they both point to node id's. D3indepth.com says this:

> ForceLink pushes linked elements to be a fixed distance apart. It requires an array of links that specify which elements we want to link together. Each link object specifies a source and target element.

#### Adding the data to the simulation
Here I add the nodes and the links to the simulation. I also call tick which positions the nodes and links correctly.
```
 simulation
        .nodes(nodes)
        .on("tick", ticked);

 simulation.force("link")
        .links(links);
```

#### Tick
To update the nodes and links correctly you should use the tick event. Ticked is called whenever the simulation iterates over the array (nodes and links). D3indepth.com says the following about tick:

> Each time the simulation iterates the function ticked will be called. This function joins the nodes array to circle elements and updates their positions

```
function ticked() {
        link
            .attr("x1", function(d) { return d.source.x; })
            .attr("y1", function(d) { return d.source.y; })
            .attr("x2", function(d) { return d.target.x; })
            .attr("y2", function(d) { return d.target.y; });

        node
            .attr("transform", function(d) {
                return "translate(" + d.x + "," + d.y + ")";
            })
    }
```


Citation source: [d3indepth.com](https://www.d3indepth.com/force-layout/)

