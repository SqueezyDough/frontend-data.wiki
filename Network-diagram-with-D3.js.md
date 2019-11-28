## Network diagram example
I've experimented with many other network diagrams. Most of them had some critical flaws which ended up with me looking for another example. More on that on the experiments page. In the end I've ended up with [this](https://bl.ocks.org/heybignick/3faf257bbbbc7743bb72310d03b86ee8) one. It came with labels and a drag function which worked well enough.


**Source**: [https://bl.ocks.org/heybignick/3faf257bbbbc7743bb72310d03b86ee8](https://bl.ocks.org/heybignick/3faf257bbbbc7743bb72310d03b86ee8)

***

### The data pattern
When looking at the examples all D3 network diagrams used more or less the same pattern to connect nodes with each other. Each node has a identifier. This is a name most of the time, but I also encountered an example where they used index numbers. Nodes are usually stored in an array and the nodes themselves are objects. Objects allow to add other data to the node which is important for adding extra information. 

```
{
  "nodes": [
    {"id": "Myriel", "group": 1},
    {"id": "Napoleon", "group": 1},  
    {"id": "Chenildieu", "group": 2},
    {"id": "Cochepaille", "group": 2},
    {"id": "Pontmercy", "group": 4},
    {"id": "Boulatruelle", "group": 6},
    {"id": "Eponine", "group": 4},
    {"id": "Anzelma", "group": 4},
    {"id": "Woman2", "group": 5},
    {"id": "MotherInnocent", "group": 0},
    {"id": "Gribier", "group": 0}, 
  ],
  "Links": [
    {...}
  ]
}
```
Here you can see a snippet from the example I've used to create my own network diagram. In this case the identifier are names. Each node also has a group property. This makes it possible to group nodes together. This is completely optional and I've chosen to remove this, because I didn't need it for my diagram.


***


### Connecting the nodes
The second part of the data pattern is all about setting up the connections between the nodes. Now that we have defined the nodes each with a unique identifier we can say which node(s) they are connected to. This works with a **link object** which has a **source** and a **target** property.
```
{
  "nodes": [
    {...}
  ],
  "Links": [
    {"source": "Napoleon", "target": "Myriel", "value": 1},
    {"source": "Mlle.Baptistine", "target": "Myriel", "value": 8},
    {"source": "Mme.Magloire", "target": "Myriel", "value": 10},
    {"source": "Mme.Magloire", "target": "Mlle.Baptistine", "value": 6},
    {"source": "CountessdeLo", "target": "Myriel", "value": 1},
    {"source": "Geborand", "target": "Myriel", "value": 1},
    {"source": "Champtercier", "target": "Myriel", "value": 1},
    {"source": "Cravatte", "target": "Myriel", "value": 1},
    {"source": "Count", "target": "Myriel", "value": 2},
    {"source": "OldMan", "target": "Myriel", "value": 1},
    {"source": "Valjean", "target": "Labarre", "value": 1},
    {"source": "Valjean", "target": "Mme.Magloire", "value": 3}
  ]
}
```
Here's another snippet from my example. As you can see each **link object** has a **source** and a **target** property. But there is a third property here. The **value** property defines the line width which shows the connection between nodes. Again defining it here is completely optional and should only be done if the thickness of the line matters. In my case it does not so I have chosen to not add this property to my objects.

## Interactie/ gebruiksvriendelijkheid

## enter, update, exit