## About Operator Nodes
These nodes can be used to apply operations between floats and vec3fs.

## Math Node 
This node can be used to apply one of the following operations (add, subtract, multiply, divide) to two inputs (float or vec3f) and returns a value of the same type.

<img width="274" height="290" alt="image" src="https://github.com/user-attachments/assets/9f574cba-3be3-4f39-bb08-edf97a2322a4" />

## Mix Node 
This node linearly interpolates between the two input values (float or vec3) based on the mix value.

<img width="261" height="286" alt="image" src="https://github.com/user-attachments/assets/afdf772f-4e68-499d-acc6-aa6bd6e4626f" />

## Smoothstep Node
This node applies hermite interpolation between two values (the low and high edge) based on the source value.

| Vec3 Version | Float Version | 
| ------------ | ------------- | 
| <img width="266" height="240" alt="Screenshot 2025-12-07 232330" src="https://github.com/user-attachments/assets/c0a043f9-1142-40d7-8f3f-931454d6516a" /> | <img width="256" height="237" alt="Screenshot 2025-12-07 232344" src="https://github.com/user-attachments/assets/ddc6394e-002e-40f0-8081-0e7409cf8439" /> |

## Trig Math Node 
This node applies a trig function (sine, cosine, or tangent) to an input value and returns a float output.

<img width="396" height="317" alt="image" src="https://github.com/user-attachments/assets/88ac6617-498f-4596-a8b7-5cd40a1b2fca" />

## Noise Node
This node applies a noise function (FBM, Worley) to an input position (vec3f). The octave count and the scale are additional necessary fields for FBM based noise. While the scale is the only additional necessary field for Worley based noise.

<img width="263" height="287" alt="image" src="https://github.com/user-attachments/assets/db099e13-0cb5-42f3-a8c5-616add2593ed" />

