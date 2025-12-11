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
Baking projects data from the highpoly to lowpoly. Sometimes, especially with very curved surfaces, the default projection for the bake causes unwanted distortions which deviate greatly from the original highpoly. This is a problem in particular with a continuous mesh having smooth surface normals and abrupt angle changes. Distortion is more exaggerated the more the lowpoly differs from the highpoly.

Paint Skew allows the bake direction of individual surfaces to be finely adjusted by manually painting a greyscale map. This map influences how much the projection uses either smoothed surface normals of the cage vs the unsmoothed lowpoly face normals. Many bad distortions can be mitigated by allowing a specific area to trend toward the unsmoothed direction instead of the smoothed.

##### Before and After Paint Skew
The extreme difference between the highpoly pant leg and the lowpoly is due to the lowpoly wrapping underneath at the edge, causing extreme surface smoothing despite the intent for an abrupt flat edge. This causes the projection to warp and essentially scan somewhat upward to the edge of the pant leg. As a result, when viewed from the front or above, the pant leg contains obvious edge distortions.
![Original bake artifacts](https://private-user-images.githubusercontent.com/10729295/525169590-2aee42e9-76ff-4454-bb3b-15200f315769.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NjU0MjMzMjYsIm5iZiI6MTc2NTQyMzAyNiwicGF0aCI6Ii8xMDcyOTI5NS81MjUxNjk1OTAtMmFlZTQyZTktNzZmZi00NDU0LWJiM2ItMTUyMDBmMzE1NzY5LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNTEyMTElMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjUxMjExVDAzMTcwNlomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWZiY2EyZWI3MGU0NjMwNWE5OTBiZjMzM2NjNWE4OTVlMmEzNzNiY2YyMjY0ODdiOTEzNDNjMWMwYjczNDIxZTEmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.ZnCaHv0RjZlq8ae_V1vCaX_t26oMPCo0xk3DHyMQDvY)

Adjusting the projection direction of just the edge of the pant leg using Paint Skew will force it to project from a more straight angle to this surface, overriding the original default smoothing.

![Paint skew corrections](https://private-user-images.githubusercontent.com/10729295/525170259-71cbccc8-b8a3-4cb5-8c24-0ae2d35f0d6c.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NjU0MjM1NzAsIm5iZiI6MTc2NTQyMzI3MCwicGF0aCI6Ii8xMDcyOTI5NS81MjUxNzAyNTktNzFjYmNjYzgtYjhhMy00Y2I1LThjMjQtMGFlMmQzNWYwZDZjLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNTEyMTElMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjUxMjExVDAzMjExMFomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTZmNDg1MTViNTczYTFmNGI4ZDg4ZGNjNzZjMTcyMzc1Mzc4MzAwNTE4YzI5YjUyOTFiMDJjNDg4MGRmYzIwYmImWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.BMfu1RLBobTZcY6-oi28_I4pc3ykwnSuwnbQHNPAkk8)

The manual correction looks better in most angles. It only looks less accurate when viewed from the old projection angle. Overall, manual correction of extreme cases is an obvious improvement.

![Old projection comparison](https://private-user-images.githubusercontent.com/10729295/525170517-d518a254-3513-47fa-a21e-65cbe0f8453d.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NjU0MjM1NzAsIm5iZiI6MTc2NTQyMzI3MCwicGF0aCI6Ii8xMDcyOTI5NS81MjUxNzA1MTctZDUxOGEyNTQtMzUxMy00N2ZhLWEyMWUtNjVjYmUwZjg0NTNkLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNTEyMTElMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjUxMjExVDAzMjExMFomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWM1N2FjNmNiMmNjNzkyNzA1Yzc1Yjk4NTczODQ4NGZlM2U0Y2UzODZlMWYyNDNhYTI2YjQ0OGVhOWQ1YjdkNzImWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.ysy9P-7aCF4tp1JfqtNIFnp2EvXqQM5mHxlEx_7SpMY)


