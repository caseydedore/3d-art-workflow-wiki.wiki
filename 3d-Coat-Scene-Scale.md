When setting up a new model in 3d Coat, make sure to import a placeholder model from another package with reliable measurements. It's nice to have a larger scale in 3d Coat so that camera navigation, clipping, etc is easier to manage in tight spaces.

# Blender

- Use the default cube (located at world origin, dimensions 2x2x2).
- Scaled x 10, making the final dimensions 20x20x20.
- Export as **fbx**.

# 3d Coat

- Create a surface layer in the sculpt room and make it active (currently selected).
- Import cube. Make sure to import without voxelization. Before applying, reset the scale! The scale can be off based on previous operations. Do not use auto-scale.
https://user-images.githubusercontent.com/10729295/88251485-c8bcd780-cc5f-11ea-8ff6-8507f0686847.png
https://user-images.githubusercontent.com/10729295/88251394-9317ee80-cc5f-11ea-9ebe-86d5bd426652.png
- Turn on wireframe to see the result. This can be voxelized for more detail later.
https://user-images.githubusercontent.com/10729295/88251439-ac209f80-cc5f-11ea-80af-fd2625b1e3b8.png

It is far better to rely on an external standard than it is to attempt to work with 3d Coat scene scale.