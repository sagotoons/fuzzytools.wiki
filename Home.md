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
* All custom properties in Scene Builder ('Sky', 'HDRI' and 'Floor Shadow') can be animated, but the shader properties controlled by these custom properties don't update automatically in the viewport during a frame change. An option (button) 'Scene Animation' will appear in the Scene Builder panel header to still update the properties, but due to a slight drop in frame rate this option is disabled by default. This option is enabled automatically during rendering.
* Operator 'Optimize EEVEE' in Scene Builder sets the Depth of Field Max Size to 3 px to improve DoF treatment on Fuzzy Floor shadows. This could create noise in renders with strong DoF. To remove noise, either increase Render Samples or increase Depth of Field Max Size, or a combination of the two. 
* Operator 'Rename as Variant' in Camera Control only works with the naming convention 'CAM.###' as created by Fuzzy Tools.