# Combine UVs / Surface Materials

When baking to a retopo mesh in multiple phases, multiple surface materials are created. These can be seen in the Paint room and the UV room. Even when there is only 1 UV set present in the Retopo room, multiple will exist in the UV room.

Multiple surface materials can cause memory issues on complicated bakes with high resolution textures, as well as upon export to texture files outside 3D Coat. It's often best to merge surface materials, which can only be done indirectly through the UV room. This is done by merging and applying the merge of UV sets there.

## Multiple UVs / Surface Materials Scenario

