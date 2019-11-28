## What is a force simulation?
A force simulation are one of the most complex type of graphs and are quite different from other graph types. D3indepth.com says the following:

> D3’s force layout uses a physics based simulator for positioning visual elements. Forces can be set up between elements, for example:
>
> * all elements repel one another
> * elements are attracted to center(s) of gravity
> * linked elements (e.g. friendship) are a fixed distance apart (network visualisation)
> * elements may not overlap (collision detection)
> * The force layout allows us to position elements in a way that would be difficult to achieve using other means.

Each time the simulation iterates over the array the `ticked` function will be called. D3indepth.com continues with explain how. what you can do with force.
> * forceCenter (for setting the center of gravity of the system)
> * forceManyBody (for making elements attract or repel one another)
> * forceLink (for creating a fixed distance between connected elements)


### ForceLink
The most important function for a network graph is ForceLink. It links the nodes together based on an array of objects which all have a `target` and a `source` property where they both point to node id's. D3indepth.com says this:

> ForceLink pushes linked elements to be a fixed distance apart. It requires an array of links that specify which elements we want to link together. Each link object specifies a source and target element.


Citation source: [d3indepth.com](https://www.d3indepth.com/force-layout/)

