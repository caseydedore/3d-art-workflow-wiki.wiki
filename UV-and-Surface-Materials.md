# Combine UVs / Surface Materials

When baking to a retopo mesh in multiple phases, multiple surface materials are created. These can be seen in the Paint room and the UV room. Even when there is only 1 UV set present in the Retopo room, multiple will exist in the UV room.

Multiple surface materials can cause memory issues on complicated bakes with high resolution textures, as well as upon export to texture files outside 3D Coat. It's often best to merge surface materials, which can only be done indirectly through the UV room. This is done by merging and applying the merge of UV sets there.

## Multiple UVs / Surface Materials Scenario

![](https://user-images.githubusercontent.com/10729295/59483639-24911c00-8e23-11e9-8017-64150e65f580.png)

This character consists of a handful of Retopo objects sharing one UV set (Retopo room UV set). Each object was baked in it's own pass. For each bake, a new surface material has been generated.

Retopo objects.

![](https://user-images.githubusercontent.com/10729295/59483664-396daf80-8e23-11e9-9fc4-07634546fc33.png)

UV set.

![](https://user-images.githubusercontent.com/10729295/59483926-8736e780-8e24-11e9-88db-dc890783c6a5.png)

Surface materials in the Bake room.

![](https://user-images.githubusercontent.com/10729295/59483578-eeec3300-8e22-11e9-8d19-a9b67551b18a.png)

Despite being created in the Retopo room with a single UV set, exporting the textures causes a number of texture sets to be exported. Also, so many textures applied to the object can be very memory intensive with large image bakes (this character file could max ~32 GB RAM when performing intensive operations due to huge texture bakes).

Viewing the model in the UV room reveals that UV sets for the Paint object do not align with UV sets from the Retopo room. There is a UV set for each separate bake. They share the name of the original Retopo UV set.

![](https://user-images.githubusercontent.com/10729295/59483782-cfa1d580-8e23-11e9-8967-afe82d2641f1.png) 

This actually becomes an issue when exporting textures because textures take on the UV set name. During export, each identically named UV set / texture group will overwrite the last sequentially.

### Merge UV Sets in the UV Room to Merge Surface Materials

In the UV room, combine / rename UV sets as desired. Then, make sure to apply uv sets with the Apply UV-Set command. Afterward, delete unused UV sets.

![](https://user-images.githubusercontent.com/10729295/59484515-f281b900-8e26-11e9-980f-0cabc2b4840a.png)
![](https://user-images.githubusercontent.com/10729295/59484538-088f7980-8e27-11e9-8ea8-3d4c766c0a90.png)
