Baking in Retopo Room. Majority of "normal" use cases is to use Bake w/ Normal Map (Per Pixel).

### Common Use Maps

Common maps baked in 3DCoat include:
* **Albedo**, **Metalness**, **Roughness**, and similar.
  * These are best painted on Retopo (lowpoly) objects in the Paint Room using object UV maps and bitmap layers.
  * They may also be baked from vertex paint from the Sculpt (highpoly) object if that object contains them. This can be done in the Paint Room.
  * Vertex paint from the highpoly may be baked and utilized in the lowpoly bitmap paint.
     * This is helpful when painting pixel perfect regions of highpoly meshes which are used later for final painting on the lowpoly bake.
* **Normals**.
  * These are projected surface normal information from the highpoly mesh onto the to lowpoly mesh.
* **Ambient Occlusion**.
  * These may be exported explicitly or used for further painting purposes in 3DCoat.
  * Methods include baking from highpoly to lowpoly simultaneously or highpoly only and baked to lowpoly afterward.
     * When generating AO from highpoly to lowpoly simultaneously, have both sets visible and ensure _Separate Paint Objects_ option is selected. Otherwise high and low influence each other.
     * Generate AO on the highpoly first without any lowpoly objects available. Then this may be baked onto the lowpoly objects later.
        * Ensure the highpoly AO layer blending mode is changed to _Standard Blend_ to allow it to be baked onto the lowpoly. **Needs confirmation.**
  * If objects require AO to not be influenced by other objects, display only one at a time, bake, and find the resulting AO layers in the Paint Room.
     * Optionally combine the AO layers into one when done.
  * AO on highpoly objects are space and memory intensive. Optionally export AO, reimport as bitmap, and delete the original calculated AO to mitigate this.
  * If multiple AO bake passes are required on the same object, export each AO layer as color, combine externally, and reimport. This is to make a clean layer without association with the highpoly or original bake. Bakes will overwrite the lowpoly AO data. Unknown how else to do this.
* **Cavity**.
     * For use internally in the Paint Room.
     * Used by Paint tools to control the influence of the tool based on geometry convexity or concavity.


### Snap Modes
![](https://user-images.githubusercontent.com/10729295/58755244-9a48cf80-8494-11e9-8d02-b85cf9117fb9.png)

### Snap to Outer Surface
Best general use case. Works well with multiple meshes. The outermost portions of overlapping mesh will be sampled as long as the mesh is inside the bake cage. It's possible to experience artifacts where small details are concerned, especially on concave surfaces. Tuning the bake cage (range of baking) is important for these scenarios.

Example artifacts due to bake cage intersecting the lips on opposite sides, causing incorrect sampling of the lips.
![](https://user-images.githubusercontent.com/10729295/58755345-1a703480-8497-11e9-98cf-823ce9190bb3.png)

Tuning of the cage or baking range can greatly reduce issues. Decrease the range when intersection artifacts are experienced, and increase where the bake misses sampling a surface entirely.

Also note the eyebrow (1) is a separate mesh overlapping the head but is baked properly. The lips (2) now are baking without intersection artifacts.

![](https://user-images.githubusercontent.com/10729295/58755319-f6f8ba00-8495-11e9-8b2f-77dea4dd8880.png)

Note the neck, from the same bake. The neck and head (source mesh) are two separate meshes. This bake handled the juncture smoothly. The lowpoly mesh is a single mesh so normal smoothing was taken into account during the bake.

![](https://user-images.githubusercontent.com/10729295/58755320-0546d600-8496-11e9-875a-15825de14851.png)

### Snap to Closest along Normal
This can be great for single objects and objects with complicated surfaces that do not overlap. With this mode it's possible to avoid artifacts on concave surfaces that are inherent to the other snapping mode, though will poorly handle overlapping mesh detail.

Note that the eyebrow (1) is not baked properly. As a seperate mesh, it's further away from the lowpoly target mesh than the head, therefore the head is typically sampled instead. The lips (2) are one solid object and are baked well, however.

![](https://user-images.githubusercontent.com/10729295/58755290-7639be00-8495-11e9-83aa-1f2dca91251d.png)

The neck is also a separate mesh, causing sampling issues here as well.

![](https://user-images.githubusercontent.com/10729295/58755301-90739c00-8495-11e9-8dc6-cc2a875d42ca.png)

### Scan Depth Altering Tools
Use these to adjust the bake cage (bake range). Can be helpful to edit a cage so visually, but also can be difficult to use in complicated areas.

### Per-Pixel Bake Settings

With a Blender preset, using Blender 2.8 and 3DCoat 4.9.57, no Y channel flipping needs to occur when using the normal map in Blender or Unity 2019.

![](https://user-images.githubusercontent.com/10729295/96070307-c7610c80-0e54-11eb-8215-640825d8e63a.png)

**Lock normals**, **Triangulation** can be good options to use in case of normal map shading artifacts when exported to other systems. This has to be evaluated on a case-by-case basis. 

Without using these options or an explicitly triangulated mesh, I've noticed no major shading issues exporting to Blender, Eevee when simply applying a triangulation modifier (shortest diagonal) to the mesh.

If no triangulation is used in 3D Coat when baking, try using Fixed Alternate mode for triangulation in Blender.

Use the same triangulation method between apps.

3DCoat bake, for reference.

![](https://user-images.githubusercontent.com/10729295/143726432-c6610f16-4dae-4fa1-a426-03026c3ebe1a.png)

Blender pre-triangulation.

![](https://user-images.githubusercontent.com/10729295/143726454-0124922c-de8e-4ca6-a8de-fbce44c24cc7.png)

Post triangulation.

![](https://user-images.githubusercontent.com/10729295/143726450-61927352-25b7-4b59-aa61-78d8bc03a21b.png)



