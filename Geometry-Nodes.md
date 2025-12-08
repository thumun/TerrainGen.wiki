## About Geometry Nodes
These nodes contain both nodes of type input which add geometry to the scene, operator nodes that can affect said geometry, and an output node that creates/recomputes the instancing pipeline.

## Input Geometry Nodes
These nodes all have the same functionally. In that, they load a chosen model based on user input after connected to the **instancing (output)** node.

|<img width="379" height="241" alt="image" src="https://github.com/user-attachments/assets/aa79ad21-5101-40a2-9b4e-874bb0944ef5" /> | <img width="373" height="241" alt="image" src="https://github.com/user-attachments/assets/91e9f8f0-09c5-4d9a-9ab1-5a317ee425d2" /> | <img width="481" height="261" alt="Screenshot 2025-12-01 135707" src="https://github.com/user-attachments/assets/0a9cf638-f27d-43b0-94fb-de3d3d76534d" /> |
-------------------------- | -------------------------- | -------------------------- |
A user can add primitive geometry with this node (cube, sphere, plane) | A user can load their personal models with this node (GLTF and OBJs are supported) | A user can choose between our custom built-in geometry (ex. trees, rocks) to add to the terrain rather than upload their own |

## Scatter Node 
This node can be used to create instances of geometry connected to the Instancing node. The mask and threshold values can be used to create instances on points that are within the threshold value.

<img width="222" height="216" alt="image" src="https://github.com/user-attachments/assets/1c606157-7de5-4d96-9265-198e419e50b7" />

## Transform Node 
This node can be used to apply translation, rotation, and/or scale to the inputted geometry and returns the geometry with the transformations applied.

<img width="224" height="243" alt="image" src="https://github.com/user-attachments/assets/dc395d2f-59b7-4877-93d2-6d355c518daa" />

## Instancing (Output) Node 
This node triggers the instancing pipeline. The pipeline is only run if both the scatter and geometry inputs are connected to valid nodes. This can be recomputed if these inputs are altered in some regard.

<img width="222" height="141" alt="image" src="https://github.com/user-attachments/assets/01d6bee7-05f2-4bb8-b12e-2594ff8ce300" />