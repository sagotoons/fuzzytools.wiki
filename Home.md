Fuzzy Tools was created for a specific 1-person project with efficiency and a multi-camera workflow in mind.  
Fuzzy Tools is optimized for an EEVEE pipeline, but many aspects still work outside of EEVEE.  
Fuzzy Tools has some focus on hair, but any project without hair can still heavily benefit from Fuzzy Tools.


## Wiki Pages
- [Scene Builder](https://github.com/sagotoons/fuzzytools/wiki/Scene-Builder)
  * [Scene Builder - Properties](https://github.com/sagotoons/fuzzytools/wiki/Scene-Builder-‐-Properties)
- [Fuzzy View](https://github.com/sagotoons/fuzzytools/wiki/Fuzzy-View)
- [Camera Control](https://github.com/sagotoons/fuzzytools/wiki/Camera-Control)

## Limitations
* Ironically, Scene Builder does not work well with multiple blender Scenes. Specifically, with the creation of the Outliner Collections.

* Most properties in Scene Builder ('Background', 'HDRI' and 'Floor Shadow') can be animated. However, the Background properties are custom properties, which means they don't update the world shader automatically during a frame change. The option (button) 'Scene Animation' will appear in the Scene Builder header to still update the shader accordingly, but this is disabled by default due to a slight drop in frame rate. This option is enabled automatically during rendering.

   ![](https://github.com/sagotoons/fuzzytools/blob/9e90253d920060f5e69e12696713bec3bb6f20a2/images/sceneBuilder_animate.png)

* Operator 'Optimize EEVEE' in Scene Builder sets the Depth of Field Max Size to 3 px to improve DoF treatment on Fuzzy Floor shadows. This could create noise in renders with strong DoF. To remove noise, either increase Render Samples or increase Depth of Field Max Size, or a combination of the two. 

* Operator 'Rename as Variant' in Camera Control only works with the naming convention 'CAM.###' as created by Fuzzy Tools.