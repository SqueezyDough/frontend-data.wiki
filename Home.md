# Sprint review
## Concept
### NMVW RDF Network Diagram
The NMVW database is quite complex in nature. It relational basis is structured in triples, which means that an item has a relation with a subject, a predicate and an object. I want to visualise the complexity of this database to create a better understanding of its complex structure for both new and well-trained users.

![RDF](https://s3.amazonaws.com/dev.assets.neo4j.com/wp-content/uploads/20180227014448/neo4j-rdf-graph-database-reasoning-engine.png)

A RDF Structure visualisation from [source](https://s3.amazonaws.com/dev.assets.neo4j.com/wp-content/uploads/20180227014448/neo4j-rdf-graph-database-reasoning-engine.png)

#### Graph type
A network diagram seems to be the best candidate to visualise this data structure. A network diagram is used to show how objects are connected to each other. An object is presented as a node. The node can be connected with multiple other nodes and can be grouped together to form dedicated clusters. 

![Prototype](https://github.com/SqueezyDough/frontend-data/blob/master/github/network.png)

#### Interaction
* Click on node shows tooltip with details and link
* Search uri via search box updates the diagram and shows the relations of the uri within the database






