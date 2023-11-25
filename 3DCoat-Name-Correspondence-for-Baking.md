### Name Correspondence for Baking

Using 3DCoat for baking, it is possible to isolate bake influence so that only identically named highpoly (Sculpt) object details will be captured for the lowpoly (Retopo) equivalent. This includes the children of matching objects in the highpoly. beneath This is useful in a situation where multiple lowpoly objects are in close proximity.

The option is under the Bake menu.

![](https://user-images.githubusercontent.com/10729295/90340045-31bb1500-dfaa-11ea-9463-1e5c8c616409.png)

An example object set in which baked details easily bleed to in correct objects due to proximity. Note the object hierarchy.

![](https://user-images.githubusercontent.com/10729295/90340606-47323e00-dfae-11ea-9c57-196ef73c4267.png)
![](https://user-images.githubusercontent.com/10729295/90340717-0981e500-dfaf-11ea-8526-473362b155b3.png)

When baking without Name Correspondence, there are details bleeding over from the bandolier to the shirt and vice versa.

![](https://user-images.githubusercontent.com/10729295/90340157-f836d980-dfaa-11ea-9f6e-d33901901072.png)
![](https://user-images.githubusercontent.com/10729295/90340182-3502d080-dfab-11ea-9a41-527e22beeb06.png)

Again using Named Correspondence, changing no other settings.

![](https://user-images.githubusercontent.com/10729295/90340125-b9088880-dfaa-11ea-812a-eb70e19df3a7.png)
![](https://user-images.githubusercontent.com/10729295/90340815-8e6cfe80-dfaf-11ea-896f-416d64ebada1.png)

### Issues

It appears that 3DCoat can get confused with a more complicated object hierarchy. Sometimes names correspond and the setting is enabled, but bleed over occurs between different portions of the hierarchy despite best intentions. **More investigation is needed.** If bleed issues occur it's best to just objects separately where the issues occur.



