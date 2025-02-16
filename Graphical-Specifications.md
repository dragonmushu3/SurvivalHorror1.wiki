Source odt document:
[Black_Death_Specifications.odt](https://github.com/user-attachments/files/18816400/Black_Death_Specifications.odt)



I.Environments
Static Baked Lights + few stationaries.
Most static meshes are Nanite enabled, except Walls which are Vertex Painted for blending, we’ll use LODs for those and hope for the best for Virtual Shadow Map performance.

II.Meshes
Props get one or more material instances, the mesh must be separated in multiple pieces if it will be applied a translucent material, since those are not supported by Nanite.
All materials will be instanced with control over colors, roughness and normal strength.
The materials will need base color, an ORM (Occlusion, Roughness, Metallic) and normals at the minimum.
Meshes will require a different uv set for lightmaps. (on index 1, 0 being the first texturing uv set)

III.Lightning
In the performance mode (medium settings), most lightning will be statically baked to get high fidelity at low cost. Key stationary lights with distance field shadows will be used to give quality shadowing to dynamic objects. Dynamic lights will be used very sparingly.