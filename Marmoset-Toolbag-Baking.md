Baking with Marmoset Toolbag using a Bake Project.

In general baking is assumed to be from the source highpoly to target lowpoly with UV maps. Most bake techniques will assume this workflow.

## Lowpoly
When in a Bake Project, select a Low (lowpoly) set to access lowpoly specific baking tools.

### Cage
The bake cage represents the data capture range for the lowpoly mesh. It is an envelope of the lowpoly mesh, offset by the min and max distance. Any highpoly mesh within this range will be captured in the bake.

#### Offset
The Min Offset and Max Offset control the distance of the cage from the original lowpoly mesh, creating the capture range. Adjust these values for a global adjustment to the entire cage. Fine tuning may be needed if the best general settings fail to solve specific local issues.

#### Paint Offset
The cage offset may be finely adjusted with the Paint Offset tool. This is useful for cases where undesirable local intersections occur in the bake cage to areas of the highpoly. Painting allows manual tuning of specific areas by allowing the user to paint a heightmap to offset the cage distance from the lowpoly.

#### Paint Skew
Baking projects data from the highpoly to lowpoly. Sometimes, especially with very curved surfaces, the default projection for the bake causes unwanted distortions which deviate greatly from the original highpoly.

Paint Skew allows the bake direction of individual surfaces to be finely adjusted by manually painting a greyscale map. This map influences how much the projection uses either smoothed surface normals of the cage vs the unsmoothed lowpoly face normals. Many bad distortions can be mitigated by allowing a specific area to trend toward the unsmoothed direction instead of the smoothed.

