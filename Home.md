Fuzzy Tools was created for a specific 1-person project with efficiency and a multi-camera workflow in mind.  
Fuzzy Tools is optimized for an EEVEE pipeline, but many aspects still work outside of EEVEE.  
Fuzzy Tools has some focus on hair, but any project without hair can still heavily benefit from Fuzzy Tools.


## Wiki Pages
- [Scene Builder](https://github.com/sagotoons/fuzzytools/wiki/Scene-Builder)
  * [Scene Builder - Properties](https://github.com/sagotoons/fuzzytools/wiki/Scene-Builder-‐-Properties)
- [Fuzzy Viewport](https://github.com/sagotoons/fuzzytools/wiki/Fuzzy-Viewport)
- [Camera Control](https://github.com/sagotoons/fuzzytools/wiki/Camera-Control)

## Limitations
* Ironically, Scene Builder does not work well with multiple blender Scenes. Specifically, with the creation of the layout Collections.
* Properties in Scene Builder ('Sky', 'HDRI' and 'Floor Shadow') are all custom properties, which means when animated they don't update automatically in the viewport during any frame change. An option (button) is added to still update the properties, but due to a slight drop in framerate this option is disabled by default. Rendering works fine without enabling the option.
* Operator 'Optimize EEVEE' in Scene Builder sets the Depth of Field Max Size to 3 px to improve DoF treatment on Fuzzy Floor shadows. This could create noise in renders with strong DoF. To remove noise, either increase Render Samples or increase Depth of Field Max Size, or a combination of the two. 
* Operator 'Rename as Variant' in Camera Control only works with the naming convention 'CAM.###' as created by Fuzzy Tools.