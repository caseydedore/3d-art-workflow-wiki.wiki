### Lock Normals
Very important setting to consider before and after baking. Preserve object's normals instead of recalculating them for the bake. Lock these when the desire is to use the object normals in other systems as well. Otherwise, recalculating them means that in each other system, these should be recalculated as well.

If the mesh was created in the 3DCoat Retopo Room, it has custom normal smoothing. If this mesh is used for the bake it must be exported and used wherever the normal maps are also used! Otherwise there will be unavoidable artifacts in the normals maps due to incorrect mesh normal normal calculation from other systems.

Example, Lock Normals between 3DCoat and Blender. Blender should keep Autosmooth Normals enabled (as is by default). If a triangulation modifier is used in Blender, ensure Keep Normals is used. This way, 3DCoat baked with the object normals, and Blender displays with the object normals.

[Triangulation method is Beauty with Keep Normals.]

Example, no Lock Normals. Blender should then disable Autosmooth Normals.

[Triangulation method should be set to Beauty but not Keep Normals.]

### Triangulation
Enforce triangulation for the bake. Might help with shading issues and triangulation artifacts. At worst case, import an explicitly triangulated mesh for the bake. Afterward use the same mesh in other systems. It seems that most systems have similar triangulation algorithms and this is less often an issue as long as the mesh normals are carefully considered.

Needs further testing, but Blender's Beauty or Shortest Diagonal triangulation method seems close to 3DCoat's triangulation.