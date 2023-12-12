### Lock Normals
Very important setting to consider before and after baking. Preserve object's normals instead of recalculating them for the bake. Lock these when the desire is to use the object normals in other systems as well. Otherwise, recalculating them means that in each other system, these should be recalculated as well.

Example, Lock Normals between 3DCoat and Blender. Blender should keep Autosmooth Normals enabled (as is by default). Blender should use a triangulation modifier with mode set to Beauty, seemingly matching 3DCoats Delauney triangulation method. Blender triangulation modifier should be set to Keep Normals. this way, 3DCoat baked with the object normals, and Blender displays with the object normals.

Example, no Lock Normals. Blender should then disable Autosmooth Normals and the triangulation method should be set to Beauty but not Keep Normals.

### Triangulation
Enforce triangulation for the bake. Might help with shading issues and triangulation artifacts. At worst case, import an explicitly triangulated mesh for the bake. Afterward use the same mesh in other systems. It seems that most systems have similar triangulation algorithms and this is less often an issue as long as the mesh normals are carefully considered.