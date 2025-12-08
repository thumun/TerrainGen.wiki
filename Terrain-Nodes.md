## About Terrain Nodes
The Terrain nodes are used to control the terrain geometry itself.

## Vertex Data Node
The Vertex Data Node outputs the positions of each vertex on the terrain plane. This can be a handy node for users who wish to displace the terrain by vertex.

<img width="378" height="174" alt="image" src="https://github.com/user-attachments/assets/9ac74b26-6e73-4594-9cd2-b57d88931c1b" />

## Terrain (Output) Node
This node controls the state of the terrain geometry by computing/recomputing the pipeline based on the input to the height field of the node. If this connection is changed in some way (even further up on the node graph), then the pipeline will recompute.

The water height field helps in controlling the underwater color of the terrain. If this value is not set, it is defaulted to 0. 

The biome drop down allows for different color choices based on the biome type. 
* Grassland yields a sand texture for the coast that transitions into a grass texture 
* Desert has a sand texture throughout
* Mountain has a rocklike texture throughout 
* Tundra has a snow texture throughout

<img width="308" height="243" alt="Screenshot 2025-12-07 231003" src="https://github.com/user-attachments/assets/1bf39bc1-a552-40e6-b545-d713244a3aea" />

## Water (Output) Node
This node controls the water plane. Similar to the Terrain node, the state of the water geometry is dependent on the input to the height field and will be recomputed if there are any changes to the connected nodes' values.

<img width="291" height="131" alt="image" src="https://github.com/user-attachments/assets/030d7720-5acc-4dab-8998-8fcd490158bd" />
