# Graph measures in EEGLINK:
* Clustering coefficient: One of the most important measures of segregation is the clustering coefficient. The clustering coefficient of a particular node evaluates the density of connections formed by its neighbors. It is calculated by dividing the number of existing edges between the node’s neighbors to the number of possible edges.
* Strength: The node’s strength is defined as the sum of all edge weights connected to a node. It indicates how influential the node is with respect to other nodes. 
* Degree: The node’s degree is defined as the number of all edges connected to a node. 
* Betweenness centrality: It calculates the number of shortest paths that pass through a specific node.
* Hubs: We classified brain regions into provincial (intra-community) and connector (inter-community) hubs. The identification of these critical regions is based on the participation coefficient and the within-score graph measures.

# How tu run? 
To quantify networks, users can right click a connectivity matrix, choose ‘Quantify network’ option from the contextual menu, and explore the network by varying the graph measure and the threshold value (scaled from 0 to 1) showing the nodes with the highest score with respect to the measure selected.