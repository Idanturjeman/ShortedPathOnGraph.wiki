This node contain map of [edges](https://github.com/Idanturjeman/PokemonGame/wiki/Edge) and using a [Geo location](https://github.com/Idanturjeman/PokemonGame/wiki/Geo-Location).

## The functions methods

* ### hasnei(node_info node)
Check if there any neighbors to this node.

* ### addNi(NodeInfo node, double weight)
Adds a node as neighbor and created a weighted edge.

* ### removeNi(NodeInfo node)
remove the node from list of neighbors and remove the edge.

* ### String forSaving()
Return a string with the nodes information, for saving the node info in a file.

* ### setEdge(node_info ni, double weight)
 Update the weight of the edge between this node and the inputted node.

* ### getFather()
Getting the node that we come from.

* ### setFather(node_data father)
Setting the node that we come from.

* ### getKey()
Return the key of the node, which is the node id.

